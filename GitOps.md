# GitOps

Git is the source of truth for IdMux code, build rules, and deployment inputs.

## Change flow

1. Create a short-lived branch from `main`.
2. Make one focused change.
3. Run the local checks.
4. Open a pull request with the security impact and test evidence.
5. Wait for CI, lint, and image security checks.
6. Merge the pull request into `main`.
7. Create a release tag such as `v0.1.0`.
8. Deploy the image by digest.

Do not edit a running environment by hand. Make the desired state change in
Git and let the deployment system apply it.

## Releases

The release workflow builds Linux AMD64 and ARM64 images, publishes to GHCR,
and creates SBOM and provenance data. It blocks on high or critical Trivy
findings.

Use this form in production:

```text
ghcr.io/4nass/idmux-proxy@sha256:<digest>
```

Do not use `latest` in a production deployment.

## Secrets

Never store encryption keys, IdP cookies, tokens, or customer data in Git. Use
GitHub Environments and an external secret manager. Prefer short-lived OIDC
access over long-lived cloud credentials.

## Rollback

Roll back by changing the environment configuration to the last known-good
image digest. Record the incident, affected digest, and validation steps.
