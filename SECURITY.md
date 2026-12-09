# Security Policy

## Supported scope

This repository provides build configuration and community-built Node.js
artifacts for Android ARM64. Security reports may concern the build workflow,
repository scripts, artifact integrity, or vulnerabilities introduced by
repository-maintained code.

Node.js and bundled third-party components have their own security policies.
Please report vulnerabilities in those upstream components to their respective
maintainers as well.

## Reporting a vulnerability

Please do not publish sensitive exploit details in a public issue.

Use GitHub's **Report a vulnerability** feature on this repository, if it is
available, to send a private report. Include:

- Affected file, workflow, release, or artifact.
- Steps to reproduce the issue.
- Potential impact.
- Relevant logs or proof-of-concept details, avoiding exposure of other
  people's data.

If private vulnerability reporting is unavailable, contact the repository
maintainer privately through a contact method listed on their GitHub profile.

## Artifact verification

When possible, compare published checksums with checksums generated from the
downloaded artifact. Do not run binaries from untrusted sources.
