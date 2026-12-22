# Agent Instructions

Before starting any task in this repository:

1. Run `make agents/sync`. It writes the shared Plus3 IT instructions for this repository's tardigrade-ci version to `.agents/plus3it/AGENTS.md`.
2. Read `.agents/plus3it/AGENTS.md` and follow it together with this file. If the sync fails, tell the user, and don't guess the conventions.

These rules always apply, even without the shared instructions:

- Don't push, open pull requests, publish releases, or apply infrastructure changes unless the user asks. List those steps for a person in your final report.
- Don't edit files under `.agents/plus3it/`; they are generated and overwritten by the sync.

@.agents/plus3it/AGENTS.md


## Repository-specific

### Purpose

This repository holds Bash scripts that build LVM-enabled Enterprise Linux 8 images for AWS. The scripts partition a target disk, mount a chroot tree on it, install packages, and prepare the disk to be snapshotted and registered as an AMI (`README.md`). The scripts are `DiskSetup.sh`, `MkChrootTree.sh`, `OSpackages.sh`, `AWSutils.sh`, `PostBuild.sh`, and `Umount.sh`, run in that order. There is no application code and no Terraform.

The `build` job in `.github/workflows/build.yml` calls the reusable workflow `plus3it/spel/.github/workflows/build.yml` and passes this repository's branch as `AMIGEN8_SOURCE`. So spel consumes these scripts to build images.

### What not to run

A person runs these. They change disks, mounts, or cloud state.

- `DiskSetup.sh`, `MkChrootTree.sh`, and `Umount.sh`. They run `dd`, `parted`, `mkfs`, `mount`, and `umount` against the device in `CHROOTDEV` or `CHROOTMNT`. `Umount.sh` can overwrite the target disk with `dd if=/dev/urandom`.
- `OSpackages.sh`, `AWSutils.sh`, `PostBuild.sh`, `AzureUtils.sh`, and `XdistroSetup.sh`. They are build steps run by a person on a build host. `DualMode-GRUBsetup.sh` is copied into the chroot and run by `PostBuild.sh`.
- Triggering `.github/workflows/build.yml` (a pull request review containing `/build`, or `workflow_dispatch`). It builds images in AWS.

### Checks you can run

- `make lint` runs all lint targets, including `sh/lint` (shellcheck on `*.sh`), `ec/lint`, `yaml/lint`, and `docs/lint`. It needs no cloud access.
- `make ec/lint`, `make sh/lint`, and `make yaml/lint` run one check each.

### Files

- `*.sh` in the repository root are the build scripts. `AzureUtils.sh` and `DualMode-GRUBsetup.sh` are not in the README run order. `PostBuild.sh` calls `DualMode-GRUBsetup.sh`; nothing references `AzureUtils.sh`.
- `docs/README_*.md` document each script. `docs/README_Cross-Distro_bootstrap.md` and `docs/README_OracleLinux.md` cover other distributions.
- `.github/contributing.md`, `.github/ISSUE_TEMPLATE/`, `.github/PULL_REQUEST_TEMPLATE/`, and `.gitlab/issue_templates/` and `.gitlab/merge_request_templates/` are contribution templates.
- `Dockerfile` contains only the `FROM plus3it/tardigrade-ci:<version>` pin.

### Testing

There are no tests an agent can run. The repository has no test directory and no test workflow. Run `make lint` instead; it runs shellcheck on every `*.sh` file. CI runs the same target with `make docker/run target=lint` (through `.github/workflows/lint.yml`).

### CI/CD

- `.github/workflows/lint.yml` (Run lint and static analysis checks): runs on every `pull_request`. Calls `plus3it/actions-workflows/.github/workflows/lint.yml`, pinned to a commit. That workflow runs `make docker/run target="lint"` and actionlint.
- `.github/workflows/build.yml` (Build images): runs on a submitted `pull_request_review` whose body contains `/build`, or on `workflow_dispatch`. The `prepare` job sets the inputs. By default the builders are `amazon-ebssurrogate.minimal-ol-8-hvm` and `amazon-ebssurrogate.minimal-rhel-8-hvm`, and the CodeBuild projects are `spel-commercial` and `spel-govcloud`. The `build` job calls `plus3it/spel/.github/workflows/build.yml`, pinned to a commit.
- There is no `.gitlab-ci.yml`. The `.gitlab/` directory holds templates only.

### Releases

This repository isn't versioned or released. It has no `.bumpversion.cfg`, no `CHANGELOG.md`, and no release workflow. Skip the shared "Before you finish" steps for the changelog, `make bumpversion/*`, and the release comparison link. Don't add those files or bump a version. The only tag is `v1.0.0`.
