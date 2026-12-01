# Virtualbox Debian package installing unrelated Linux kernel packages investigation

Investigate why the upstream VirtualBox Debian packages kept installing Linux kernel packages unrelated to the running system.

<https://gitlab.com/brlin/virtualbox-unrelated-kernel-installation-investigation>  
[![The GitLab CI pipeline status badge of the project's `main` branch](https://gitlab.com/brlin/virtualbox-unrelated-kernel-installation-investigation/badges/main/pipeline.svg?ignore_skipped=true "Click here to check out the comprehensive status of the GitLab CI pipelines")](https://gitlab.com/brlin/virtualbox-unrelated-kernel-installation-investigation/-/pipelines) [![GitHub Actions workflow status badge](https://github.com/brlin-tw/virtualbox-unrelated-kernel-installation-investigation/actions/workflows/check-potential-problems.yml/badge.svg "GitHub Actions workflow status")](https://github.com/brlin-tw/virtualbox-unrelated-kernel-installation-investigation/actions/workflows/check-potential-problems.yml) [![pre-commit enabled badge](https://img.shields.io/badge/pre--commit-enabled-brightgreen?logo=pre-commit&logoColor=white "This project uses pre-commit to check potential problems")](https://pre-commit.com/) [![REUSE Specification compliance badge](https://api.reuse.software/badge/gitlab.com/brlin/virtualbox-unrelated-kernel-installation-investigation "This project complies to the REUSE specification to decrease software licensing costs")](https://api.reuse.software/info/gitlab.com/brlin/virtualbox-unrelated-kernel-installation-investigation)

## Findings

Oracle's `virtualbox-7.2` package recommends the unversioned virtual package `linux-image`. With recommendations enabled, APT's 3.0 solver can satisfy that recommendation by installing an unrelated Ubuntu kernel during a full upgrade. On the investigated host, the solver chose the VMware kernel before selecting the generic kernel that the system's existing metapackages required.

### What happened on the host

The system was Ubuntu 26.04.1 LTS (Resolute), amd64, with APT `3.2.1ubuntu0.1`, `APT::Solver "3.0"` and `APT::Install-Recommends "1"`. The active kernel when inspected was `7.0.0-43-generic`. APT policy identified Oracle's `download.virtualbox.org` Resolute repository as the source of the installed VirtualBox candidate.

The following two `apt full-upgrade` transactions are recorded in `/var/log/apt/history.log*`. The table shows the VirtualBox release changes without the Oracle build suffixes. APT logged both extra images as automatic installs.

| Date | VirtualBox upgrade | Expected new image | Extra image |
| --- | --- | --- | --- |
| 2026-09-23 | 7.2.18 → 7.2.20 | `linux-image-7.0.0-34-generic` | `linux-image-7.0.0-1006-gke` |
| 2026-12-01 | 7.2.20 → 7.2.22 | `linux-image-7.0.0-44-generic` | `linux-image-7.0.0-1007-vmware` |

The September transaction also installed the matching GKE modules. The December transaction installed the matching VMware modules and ZFS modules. The image depends on the modules, which in turn depend on the ZFS modules. A later December log entry records the purge of all three VMware packages. The September result is supported by the transaction log and provider metadata. The December dependency path was also reproduced locally.

### Why APT selected the extra image

- The outgoing Oracle package (`7.2.20-175154~Ubuntu~resolute`, from the dpkg status backup) and the incoming package (`7.2.22-175245~Ubuntu~resolute`, from the installed metadata) both list `linux-image` in `Recommends`. The Linux headers are a separate recommendation with alternatives, starting with `linux-headers-generic`. The package has no kernel image in `Depends` or `Pre-Depends`. A virtual name is satisfied by a real package declaring it in `Provides`. [Debian Policy on package relationships](https://www.debian.org/doc/debian-policy/ch-relationships.html)
- Ubuntu's versioned generic, GKE and VMware images all declare `Provides: linux-image`. That field carries no kernel flavor or running-kernel constraint. The installed generic image was already a valid provider, but the `linux-image-generic` metapackage itself lacks that provide. When the metapackage advanced from ABI 43 to ABI 44 it required a new package name, `linux-image-7.0.0-44-generic`. [Ubuntu metapackage documentation](https://ubuntu.com/project/docs/how-ubuntu-is-made/concepts/metapackages/)
- In the replay, solver 3.0 selected the VMware provider at step 539 while resolving VirtualBox. It selected the new generic image via `linux-image-generic-7.0` at step 606 and kept the old generic image later, at step 689. The old image was installed automatically in the saved state. The result is consistent with the APT maintainer's explanation that a full upgrade can resolve the recommendation before it selects the generic kernel's upgrade, while deprioritizing old providers. The trace establishes the ordering and the chosen provider. The exact ranking of all eligible providers was outside this replay. [Ubuntu bug 2169247 and the maintainer's solver analysis](https://www.mail-archive.com/ubuntu-bugs@lists.ubuntu.com/msg6331262.html)
- Oracle's installer builds host modules such as `vboxdrv` for the kernel it targets. The installed driver script defaults to the release from `uname -r`, and Oracle documents the need for matching kernel headers and build tools. Installing a VMware or GKE image does nothing to supply headers for the running generic kernel. [Oracle VirtualBox 7.2 User Guide, sections 2.4.2–2.4.3](https://download.virtualbox.org/virtualbox/7.2.0/UserManual.pdf#page=35)

### Read-only replay and controls

The December case was replayed using copies of `/var/backups/dpkg.status.0` and `/var/backups/apt.extended_states.0` and the host's cached repository indexes. The dpkg backup was dated November 30 and the automatic-install state backup November 19, so the replay reconstructs the relevant package state rather than the entire original transaction. This command uses the host's indexes and explicitly includes i386 for packages present in the saved status.

```bash
state_dir=$(mktemp -d)
cp /var/backups/dpkg.status.0 "$state_dir/status"
cp /var/backups/apt.extended_states.0 "$state_dir/extended_states"

LC_ALL=C apt -s \
  -o "Dir::State::status=$state_dir/status" \
  -o "Dir::State::extended_states=$state_dir/extended_states" \
  -o APT::Architectures::=i386 \
  -o Debug::APT::Solver=2 full-upgrade >"$state_dir/solver.log" 2>&1

rg 'Install:linux-image-7\.0\.0-(1007-vmware|4[34]-generic)|^Inst linux-.*vmware' \
  "$state_dir/solver.log"
```

The baseline trace included this line.

```text
[539] Install:linux-image-7.0.0-1007-vmware:amd64=7.0.0-1007.7 (virtualbox-7.2:amd64)
```

| Simulation variant | New generic image | VMware image and modules |
| --- | --- | --- |
| Default `full-upgrade` | Yes | Yes |
| `full-upgrade` with `--no-install-recommends` | Yes | No |
| `full-upgrade` with `--solver internal` | Yes | No |
| `apt upgrade` | Yes | No |
| `full-upgrade` with VirtualBox explicitly kept at 7.2.20 | Yes | Yes |
| Same 7.2.20 selection with only the `linux-image` recommendation deleted from its saved status stanza | Yes | No |
| Default `full-upgrade` with the old generic image marked manual in the copied automatic-install state | Yes | No |

The 7.2.20 comparison isolates the image recommendation while retaining the header recommendation. It also shows that an upgrade of VirtualBox itself is unnecessary to trigger the extra install. The original system's packages and APT settings were unchanged by the experiment. The result depends on the available packages, version candidates and installed state. A clean Ubuntu 26.04 container reproduction with historical archive snapshots is documented in the upstream report. [Ubuntu bug 2169247 reproduction and controls](https://mail-archive.com/ubuntu-bugs@lists.ubuntu.com/msg6327897.html)

### Workarounds and upstream fixes

On an affected system, compare the proposed transactions before applying an upgrade. In this replay either override preserved the generic kernel update. The classic solver changes resolution for the whole transaction. Skipping recommendations affects every package in that invocation, including VirtualBox's recommended headers and build tools, so ensure the appropriate headers for the target kernel and the necessary tools are available. [APT command-line option definitions](https://github.com/debian/apt/blob/main/apt-private/private-cmndline.cc)

```bash
apt -s full-upgrade
apt -s --solver internal full-upgrade
apt -s --no-install-recommends full-upgrade
```

Pinning individual unwanted flavors can prevent those packages from being chosen, but other providers can take their place. Marking an ABI-specific generic image manual worked as a diagnostic control and can keep that specific image from normal automatic cleanup. If removing an already installed extra kernel, first check the running release with `uname -r` and simulate purging the exact unwanted package names, preserving the active kernel and the intended kernel metapackages. [VirtualBox issue 862 and workaround reports](https://github.com/VirtualBox/virtualbox/issues/862)

The direct packaging fix is for Oracle to drop the bare `linux-image` recommendation while preserving guidance for matching headers. The Ubuntu discussion also proposes carrying the virtual provide on a stable kernel metapackage and improving solver handling of provider transitions. The inspected Oracle 7.2.22 metadata still contains the recommendation. [VirtualBox ticket 21415](https://www.virtualbox.org/ticket/21415) · [Ubuntu bug 2169247](https://bugs.launchpad.net/bugs/2169247)

## Licensing

Unless otherwise noted([comment headers](https://reuse.software/spec-3.3/#comment-headers)/[REUSE.toml](https://reuse.software/spec-3.3/#reusetoml)), this product is licensed under [the 4.0 International version of the Creative Commons Attributions-SharedAlike license](https://creativecommons.org/licenses/by-sa/4.0/), or any of its more recent versions of your preference.

This work complies to [the REUSE Specification](https://reuse.software/spec/), refer to the [REUSE - Make licensing easy for everyone](https://reuse.software/) website for info regarding the licensing of this product.
