# GlassFish 4 Scenario

Runs the EE integration tests against **GlassFish 4.1** (Java EE 7, javax namespace).

## Modules under test

- `javax-ee`
- `javax-servlet`
- `eclipselink`

## Image

The official `glassfish:4.1` image was abandoned in 2016 and cannot be pulled by Docker's
containerd image store, the default from Docker 29: its manifest gives the image config the
media type `application/octet-stream`. The test instead uses
`ghcr.io/tomdcc/miniprofiler-glassfish4:4.1`, built from [`docker/Dockerfile`](docker/Dockerfile)
(GlassFish 4.1 from Maven Central on Eclipse Temurin 8, for amd64 and arm64) by the
`.github/workflows/glassfish4-image.yml` workflow. That workflow publishes the image on pushes to
`main` that change it, and when run manually; its summary gives the digest to pin in
`gradle/images.versions.toml`.
