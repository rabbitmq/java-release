# Shared Release Workflows for the RabbitMQ Java Libraries

This repository contains the GitHub Actions workflows that release the RabbitMQ Java libraries to Maven Central.
They are meant for the repositories of the RabbitMQ organization.

A release takes two steps, both started manually in the repository of the library:

1. [`maven-prepare-release.yml`](.github/workflows/maven-prepare-release.yml), on the release branch: creates the release commits and the tag, and pushes them
2. [`maven-release.yml`](.github/workflows/maven-release.yml), on the tag: builds the release, signs it (GPG and Sigstore), attests its provenance, and uploads it to the Central Portal, where a maintainer reviews and publishes it

## Release Workflow

The release workflow has two jobs:

* `build` runs the Maven build of the library, without any secrets
* `publish` signs and uploads the files staged by the `build` job, and never runs code from the library

This way, the code of the library and its build plugins never have access to the signing key, the Central Portal token, or the identity used to sign and attest the files.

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
      rehearsal-version: ${{ inputs.rehearsal-version }}
      sigstore: ${{ inputs.sigstore }}
    secrets:
      CENTRAL_USERNAME: ${{ secrets.CENTRAL_USERNAME }}
      CENTRAL_TOKEN: ${{ secrets.CENTRAL_TOKEN }}
      MAVEN_GPG_PRIVATE_KEY: ${{ secrets.MAVEN_GPG_PRIVATE_KEY }}
      MAVEN_GPG_PASSPHRASE: ${{ secrets.MAVEN_GPG_PASSPHRASE }}
```

If the library needs something else before Maven, add `setup-command` to the inputs of both workflows, for example `setup-command: make deps`.
In the release workflow, it runs in the `build` job, without any secrets.
It must not change files under version control.
Use a fixed command, never one built from a workflow input or another expression.

A rehearsal runs the whole release workflow on a branch, with a throwaway version like `1.8.0-rehearsal.1`.
Drop the deployment in the Central Portal afterwards.

## Verifying a Release

[VERIFYING.md](VERIFYING.md) explains how to check the signatures and the provenance of a release.

## License

[Apache License 2.0](LICENSE)
