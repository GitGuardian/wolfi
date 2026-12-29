# Loki

This image contains the loki application for log aggregation. loki can be used to stream, aggregate, and query logs from apps and infrastructure.

## Versions

| 📌 Version    | ⬇️ Pull URL                                  |
| ------------ | ------------------------------------------- |
| latest       | ghcr.io/gitguardian/wolfi/loki:latest       |
| latest-shell | ghcr.io/gitguardian/wolfi/loki:latest-shell |
| 3.7          | ghcr.io/gitguardian/wolfi/loki:3.7          |
| 3.7-shell    | ghcr.io/gitguardian/wolfi/loki:3.7-shell    |
| 3.7.11       | ghcr.io/gitguardian/wolfi/loki:3.7.11       |
| 3.7.11-shell | ghcr.io/gitguardian/wolfi/loki:3.7.11-shell |
| 3.7.10       | ghcr.io/gitguardian/wolfi/loki:3.7.10       |
| 3.7.10-shell | ghcr.io/gitguardian/wolfi/loki:3.7.10-shell |
| 3.7.9        | ghcr.io/gitguardian/wolfi/loki:3.7.9        |
| 3.7.9-shell  | ghcr.io/gitguardian/wolfi/loki:3.7.9-shell  |
| 3.7.8        | ghcr.io/gitguardian/wolfi/loki:3.7.8        |
| 3.7.8-shell  | ghcr.io/gitguardian/wolfi/loki:3.7.8-shell  |
| 3.7.7        | ghcr.io/gitguardian/wolfi/loki:3.7.7        |
| 3.7.7-shell  | ghcr.io/gitguardian/wolfi/loki:3.7.7-shell  |
| 3.7.6        | ghcr.io/gitguardian/wolfi/loki:3.7.6        |
| 3.7.6-shell  | ghcr.io/gitguardian/wolfi/loki:3.7.6-shell  |
| 3.7.3        | ghcr.io/gitguardian/wolfi/loki:3.7.3        |
| 3.7.3-shell  | ghcr.io/gitguardian/wolfi/loki:3.7.3-shell  |
| 3.7.2        | ghcr.io/gitguardian/wolfi/loki:3.7.2        |
| 3.7.2-shell  | ghcr.io/gitguardian/wolfi/loki:3.7.2-shell  |
| 3.7.1        | ghcr.io/gitguardian/wolfi/loki:3.7.1        |
| 3.7.1-shell  | ghcr.io/gitguardian/wolfi/loki:3.7.1-shell  |
| 3.6.10       | ghcr.io/gitguardian/wolfi/loki:3.6.10       |
| 3.6.10-shell | ghcr.io/gitguardian/wolfi/loki:3.6.10-shell |

## ✅ Verify the Provenance

GitHub CLI ([gh](https://cli.github.com/)) can be used to retrieve the build provenance, which details the exact commit, workflow, and runner that produced the image:

- **Production image**

```shell
gh attestation verify \
  --owner gitguardian \
  oci://ghcr.io/gitguardian/wolfi/loki:latest
```

- **Shell image**

```shell
gh attestation verify \
  --owner gitguardian \
  oci://ghcr.io/gitguardian/wolfi/loki:latest-shell
```

## 📦 **Image Verification**

All official images are **cryptographically signed** using [Sigstore Cosign](https://www.sigstore.dev/).

### ✅ Verify the Image Signature

To ensure the image is authentic and has not been tampered with, use the following command:

- **Production image**

```shell
cosign verify \
  --certificate-oidc-issuer=https://token.actions.githubusercontent.com \
  --certificate-identity=https://github.com/GitGuardian/wolfi/.github/workflows/release.yaml@refs/heads/main \
  ghcr.io/gitguardian/wolfi/loki:latest | jq
```

- **Shell image**

```shell
cosign verify \
  --certificate-oidc-issuer=https://token.actions.githubusercontent.com \
  --certificate-identity=https://github.com/GitGuardian/wolfi/.github/workflows/release.yaml@refs/heads/main \
  ghcr.io/gitguardian/wolfi/loki:latest-shell | jq
```

### 📦 **Image SBOMs**

To enhance transparency, we generate SBOMs for each release. SBOMs are available directly from the container registry
and can be verified using using [Sigstore Cosign](https://www.sigstore.dev/).

#### ✅ Verify the Image Attestations

- **Production image**

```shell
cosign verify-attestation \
  --type=https://spdx.dev/Document \
  --certificate-oidc-issuer=https://token.actions.githubusercontent.com \
  --certificate-identity=https://github.com/GitGuardian/wolfi/.github/workflows/release.yaml@refs/heads/main \
  ghcr.io/gitguardian/wolfi/loki:latest
```

- **Shell image**

```shell
cosign verify-attestation \
  --type=https://spdx.dev/Document \
  --certificate-oidc-issuer=https://token.actions.githubusercontent.com \
  --certificate-identity=https://github.com/GitGuardian/wolfi/.github/workflows/release.yaml@refs/heads/main \
  ghcr.io/gitguardian/wolfi/loki:latest-shell
```

This will pull in the signature for the attestation specified by the --type parameter, which in this case is the SPDX attestation. You will receive output that verifies the SBOM attestation signature in cosign's transparency log:

```shell
Verification for ghcr.io/gitguardian/wolfi/loki:latest --
The following checks were performed on each of these signatures:
  - The cosign claims were validated
  - Existence of the claims in the transparency log was verified offline
  - The code-signing certificate was verified using trusted certificate authority certificates
Certificate subject: https://github.com/GitGuardian/wolfi/.github/workflows/release.yaml@refs/heads/main
Certificate issuer URL: https://token.actions.githubusercontent.com
GitHub Workflow Trigger: push
GitHub Workflow SHA: ced6b3cfab1341509de55bff7c0389ce81f73aae
GitHub Workflow Name: python
GitHub Workflow Repository: GitGuardian/wolfi
GitHub Workflow Ref: refs/heads/main
...
```

#### ✅ Download the Image SBOM Attestations

To download an attestation, use the `cosign` download attestation command and provide both the predicate type and the build platform. For example, the following command will obtain the SBOM for the python image on `linux/amd64`:

- **Production image**

```shell
cosign download attestation \
  --platform=linux/amd64 \
  --predicate-type=https://spdx.dev/Document \
  ghcr.io/gitguardian/wolfi/loki:latest | jq -r .payload | base64 -d | jq .predicate
```

- **Shell image**

```shell
cosign download attestation \
  --platform=linux/amd64 \
  --predicate-type=https://spdx.dev/Document \
  ghcr.io/gitguardian/wolfi/loki:latest-shell | jq -r .payload | base64 -d | jq .predicate
```
