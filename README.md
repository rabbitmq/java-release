# Shared Release Workflows for the RabbitMQ Java Libraries

This repository contains the GitHub Actions workflows that release the RabbitMQ Java libraries to Maven Central.
They also release the [Java tools distributed as binaries on GitHub](#tools-released-on-github).
They are meant for the repositories of the RabbitMQ organization.

A release takes two steps, both started manually in the repository of the library:

1. [`maven-prepare-release.yml`](.github/workflows/maven-prepare-release.yml), on the release branch: creates the release commits and the tag, and pushes them
2. [`maven-release.yml`](.github/workflows/maven-release.yml), on the tag: builds the release, signs it (GPG and Sigstore), attests its provenance, and uploads it to the Central Portal, where a maintainer reviews and publishes it

## Release Workflow

The release workflow has two jobs:

* `build` runs the Maven build of the library, without any secrets
* `publish` signs and uploads the files staged by the `build` job, and never runs code from the library

This way, the code of the library and its build plugins never have access to the signing key, the Central Portal token, or the identity used to sign and attest the files.

## Security Model

This applies to both release workflows, `maven-release.yml` and `github-release.yml`:

* **Trust boundary:** the code of the calling repository (POM, build plugins, scripts) is not trusted and only runs in the `build` job. The `publish` job only runs the code of the workflow, and handles the files from the `build` job as data
* **Permissions:** the `build` job can only read the repository. The `publish` job has the secrets of a protected environment, and the permissions to sign, to attest, and, for a GitHub release, to create it
* **Files:** the `publish` job gets the files by artifact ID, so another job of the run cannot replace them. It accepts only the files expected for the version, as listed by the caller (`coordinates` or `files`)
* **Isolation:** each job runs on a new GitHub-hosted runner, without any cache
* **Dependencies:** the actions are pinned by commit
* **Parameters:** the JDK version, the commands, and the expected files are in the workflow of the caller, at the commit recorded in the provenance. The provenance does not record the values entered to start a run, but they cannot change the content of a release: `rehearsal-version` is refused on a tag, and `sigstore` only controls the Sigstore signature files

`maven-prepare-release.yml` creates the commits and the tag that a release is built from.
It has no access to the secrets and does not sign or attest anything.

## Requirements for a Library

* A `release-versions.txt` file with `RELEASE_VERSION`, `DEVELOPMENT_VERSION`, and `RELEASE_BRANCH`
* The Maven wrapper, and a `release` profile that builds the main, sources, and javadoc JARs
* `central-publishing-maven-plugin` 0.12.0 or later: it prepares the files to publish (Maven repository layout and checksums) in the `build` job, but does not upload them
* A single-module Maven project
* A `maven-central` environment with required reviewers, limited to the release branches and the `v*` tags, with these secrets: `CENTRAL_USERNAME`, `CENTRAL_TOKEN`, `MAVEN_GPG_PRIVATE_KEY`, and `MAVEN_GPG_PASSPHRASE`
* If the repository only allows selected actions: `sigstore/cosign-installer`, in addition to the actions created by GitHub

## Usage

Pin the workflows to the commit of a release of this repository, and pass the secrets by name (do not use `secrets: inherit`).

`.github/workflows/prepare-release.yml`:

```yaml
name: Prepare release

on:
  workflow_dispatch:
    inputs:
      dry-run:
        description: 'Run release:prepare in dry-run mode only (no commit, no tag, no push)'
        type: boolean
        default: false

permissions: {}

concurrency:
  group: release
  cancel-in-progress: false

jobs:
  prepare:
    permissions:
      contents: write # pushes the release commits and the tag
    uses: rabbitmq/java-release/.github/workflows/maven-prepare-release.yml@<commit SHA> # <version>
    with:
      java-version: '11'
      dry-run: ${{ inputs.dry-run }}
```

`.github/workflows/release.yml`:

```yaml
name: Release

on:
  workflow_dispatch:
    inputs:
      rehearsal-version:
        description: 'Throwaway version for a rehearsal (e.g. 1.8.0-rehearsal.1), empty for a real release'
        type: string
        default: ''
      sigstore:
        description: 'Generate Sigstore signature files'
        type: boolean
        default: true

permissions: {}

concurrency:
  group: release
  cancel-in-progress: false

jobs:
  release:
    permissions:
      contents: read
      id-token: write # Sigstore certificates
      attestations: write # build provenance
    uses: rabbitmq/java-release/.github/workflows/maven-release.yml@<commit SHA> # <version>
    with:
      java-version: '11'
      coordinates: com.rabbitmq:my-library
      rehearsal-version: ${{ inputs.rehearsal-version }}
      sigstore: ${{ inputs.sigstore }}
    secrets:
      CENTRAL_USERNAME: ${{ secrets.CENTRAL_USERNAME }}
      CENTRAL_TOKEN: ${{ secrets.CENTRAL_TOKEN }}
      MAVEN_GPG_PRIVATE_KEY: ${{ secrets.MAVEN_GPG_PRIVATE_KEY }}
      MAVEN_GPG_PASSPHRASE: ${{ secrets.MAVEN_GPG_PASSPHRASE }}
```

`coordinates` is the `groupId:artifactId` of the library. It is optional, but always set it: the `publish` job then accepts only the POM and the main, sources, and javadoc JARs of the library, and computes their checksums.
Check the value before the release: the workflow runs from the tag, so a mistake cannot be fixed without another version.

If the library needs something else before Maven, add `setup-command` to the inputs of both workflows, for example `setup-command: make deps`.
In the release workflow, it runs in the `build` job, without any secrets.
It must not change files under version control.
Use a fixed command, never one built from a workflow input or another expression.

A rehearsal runs the whole release workflow on a branch, with a throwaway version like `1.8.0-rehearsal.1`.
Drop the deployment in the Central Portal afterwards.

## Tools Released on GitHub

[`github-release.yml`](.github/workflows/github-release.yml) replaces `maven-release.yml` for a tool that is not on Maven Central.
Its `build` job runs a command of the tool, and its `publish` job attests the files, signs them with GPG, and creates the GitHub release.
There are no Sigstore signature files, the attestation is enough.

The tool needs:

* The `release-versions.txt` file and the Maven wrapper, as for a library
* A command that builds the files of the release and copies them to the `packages` directory. It must take the version from the POM and must not sign the files. It can add `.md5` and `.sha256` files, but the `publish` job computes them again
* A `release` environment with required reviewers, limited to the release branches and the `v*` tags, with these secrets: `MAVEN_GPG_PRIVATE_KEY` and `MAVEN_GPG_PASSPHRASE`

The `prepare-release.yml` workflow is the same as for a library.
`.github/workflows/release.yml`:

```yaml
name: Release

on:
  workflow_dispatch:
    inputs:
      rehearsal-version:
        description: 'Throwaway version for a rehearsal (e.g. 1.8.0-rehearsal.1), empty for a real release'
        type: string
        default: ''

permissions: {}

concurrency:
  group: release
  cancel-in-progress: false

jobs:
  release:
    permissions:
      contents: write # creates the GitHub release
      id-token: write # Sigstore certificate for the attestation
      attestations: write # build provenance
    uses: rabbitmq/java-release/.github/workflows/github-release.yml@<commit SHA> # <version>
    with:
      java-version: '11'
      package-command: ci/package.sh
      files: |
        my-tool-{version}.jar
        my-tool-{version}-bin.tar.gz
      rehearsal-version: ${{ inputs.rehearsal-version }}
    secrets:
      MAVEN_GPG_PRIVATE_KEY: ${{ secrets.MAVEN_GPG_PRIVATE_KEY }}
      MAVEN_GPG_PASSPHRASE: ${{ secrets.MAVEN_GPG_PASSPHRASE }}
```

`files` lists all the files of the release, without the checksums and the signatures.
The release fails if a file is missing or not in the list.

A rehearsal creates a draft GitHub release, without a tag.
Delete it afterwards.

## Verifying a Release

[VERIFYING.md](VERIFYING.md) explains how to check the signatures and the provenance of a release.

## License

[Apache License 2.0](LICENSE)
