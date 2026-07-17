# Automated Security Fixes

6 fixes applied:

1. **Dockerfile** - Pin the base image to a specific version/digest for reproducible and auditable builds. Use a specific version tag or SHA256 digest.
2. **Dockerfile** - Add a HEALTHCHECK instruction to verify the Prometheus service is responding correctly.
3. **Dockerfile** - Use more restrictive permissions. If group write is needed, ensure it's documented and intentional.
4. **Dockerfile.distroless** - Pin the base image to a specific SHA256 digest for reproducible and secure builds. Note: The digest should be updated periodically after security review.
5. **Dockerfile.distroless** - Add a HEALTHCHECK instruction to enable proper container health monitoring.
6. **Dockerfile.distroless** - Add org.opencontainers.image.version label using a build argument.
