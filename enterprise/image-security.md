---
title: Image Security
description: How DocSpring scans the Enterprise image for known vulnerabilities, and how to get each release's software bill of materials (SBOM).
---

## Vulnerability scanning

Every Enterprise image is scanned for known vulnerabilities with
[Trivy](https://trivy.dev/) before we release it. A release can't go out with a
high or critical vulnerability that has a fixed version available, unless we've
checked that it can't affect DocSpring. Recent releases in our registry are
scanned again as new vulnerabilities are published.

Each image is built on Debian 13 and installs Debian's latest security updates
when it's built. It doesn't include npm, which DocSpring doesn't use at runtime.

When you scan the image yourself (with Trivy, Grype or your registry's scanner),
expect a few hundred findings in Debian's packages that have no fix yet. Debian
leaves many of them unfixed in its stable release because they don't affect
normal use, or are minor enough to wait for a regular update. Each release
includes the fixes Debian has published by the time it's built, so upgrading to
the latest release keeps your install current.

If your scanner reports a vulnerability that has a fix and you think it affects
DocSpring, please email support@docspring.com.

## Software bill of materials (SBOM)

Releases from December 2026 onwards come with a
[CycloneDX](https://cyclonedx.org/) SBOM for each architecture's image: every
Debian package, Ruby gem, npm package and other component in it. It's attached
to the image in the registry as an OCI artifact, so you can fetch it with
[ORAS](https://oras.land/) and the same registry credentials you use to pull the
image:

```bash
IMAGE=docker.io/docspringcom/docspring-enterprise:<version>-amd64
DIGEST="$(oras discover --format json \
  --artifact-type application/vnd.cyclonedx+json "$IMAGE" \
  | jq -r '(.referrers // .manifests)[0].digest')"
oras pull --output . "docker.io/docspringcom/docspring-enterprise@$DIGEST"
```

Use `-arm64` in the tag for the ARM64 image's SBOM. The file is named
`docspring-enterprise-<version>-<arch>.cdx.json`. ORAS needs the registry in
the image name (`docker.io/`, or your mirror's host), where Docker fills it in. The
[releases page](https://docspring.com/enterprise-releases) lists each release's
version.
