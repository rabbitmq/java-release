# Verifying a Release

The releases of the RabbitMQ Java libraries made with the workflows of this repository have, for each JAR and POM:

* a build provenance attestation, stored on GitHub: which repository, tag, and workflow the file was built from
* a Sigstore signature (`.sigstore.json`), on Maven Central
* a PGP signature (`.asc`), on Maven Central

`rabbitmq-jms-client` 2.17.0 and 3.10.0 are the first of these releases.
A release without `.sigstore.json` files on Maven Central was made before, and only has PGP signatures.
Snapshots are not signed.

The examples below use `rabbitmq-jms` 3.10.0. Adapt the file, the repository, and the tag to the library.

```shell
URL=https://repo1.maven.org/maven2/com/rabbitmq/jms/rabbitmq-jms/3.10.0
curl --fail --remote-name-all "$URL/rabbitmq-jms-3.10.0.jar{,.sigstore.json,.asc}"
```

## Provenance

With the [GitHub CLI](https://cli.github.com/):

```shell
gh attestation verify rabbitmq-jms-3.10.0.jar \
  --repo rabbitmq/rabbitmq-jms-client \
  --source-ref refs/tags/v3.10.0 \
  --signer-workflow rabbitmq/java-release/.github/workflows/maven-release.yml
```

Always set `--signer-workflow`: it checks that the file comes from the shared release workflow, where the code of the library has no access to the signing identity.

## Sigstore

With [cosign](https://docs.sigstore.dev/cosign/system_config/installation/):

```shell
cosign verify-blob rabbitmq-jms-3.10.0.jar \
  --bundle rabbitmq-jms-3.10.0.jar.sigstore.json \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  --certificate-identity-regexp '^https://github\.com/rabbitmq/java-release/\.github/workflows/maven-release\.yml@' \
  --certificate-github-workflow-repository rabbitmq/rabbitmq-jms-client \
  --certificate-github-workflow-ref refs/tags/v3.10.0
```

## PGP

The fingerprint of the key is `0A9AF2115F4687BD29803A206B73A36E6026DFCA`.

```shell
curl --fail "https://keyserver.ubuntu.com/pks/lookup?op=get&options=mr&search=0x0A9AF2115F4687BD29803A206B73A36E6026DFCA" | gpg --import
gpg --verify rabbitmq-jms-3.10.0.jar.asc rabbitmq-jms-3.10.0.jar
```

The output must contain `Good signature` and the fingerprint above.
The warning about a key that is not certified is expected.

## All at Once

[`scripts/verify-release.sh`](scripts/verify-release.sh) runs these checks on all the files of a release:

```shell
scripts/verify-release.sh --repo rabbitmq/rabbitmq-jms-client com.rabbitmq.jms rabbitmq-jms 3.10.0
```

## Exception

`com.rabbitmq.client:amqp-client` 1.8.0 was signed by a workflow of its own repository.
Use `rabbitmq/rabbitmq-amqp-java-client/.github/workflows/reusable-maven-release.yml` as the signer workflow.
