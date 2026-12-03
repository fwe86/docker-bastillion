# Corresponding source for the runtime base image

The published image was built from the immutable base image:

eclipse-temurin:21-jre-noble@sha256:4a673699672c04b06a19246c9e8e9ddfc2ef1bfc92a9a0848700703029a4f28b

The exact platform manifests inspected for package/source mapping were:

- linux/amd64: eclipse-temurin:21-jre-noble@sha256:4f118fe06b935715b14d033eeb156ceaf9cbd5707ef6d0d668aa9c9159f8a5ef
- linux/arm64: eclipse-temurin:21-jre-noble@sha256:25a91951d0d1baa17329ed6989a83e802dea0dda7a4655c6004b820aadefb269

Complete corresponding source material collected for the Ubuntu packages
present in both published architectures and for the Eclipse Temurin/OpenJDK
runtime is available without charge through both of these locations:

- OCI/GHCR artifact: ghcr.io/fwe86/docker-bastillion@sha256:b3071c80bf9b78d3ae5aa227ffb44f18458e63d0bc6da75055fdfd15be02e0d0
- GitHub Release asset: https://github.com/fwe86/docker-bastillion/releases/download/source-6.0.5-40a466652480-4a673699672c/docker-bastillion-6.0.5-base-sources-40a466652480-4a673699672c.tar.gz

Source archive SHA-256:

a5645223ab29e5157d317be39d2d3c852dce6f7916db0f1987f7841e2623c1dd

To retrieve the immutable OCI artifact by digest:

oras pull ghcr.io/fwe86/docker-bastillion@sha256:b3071c80bf9b78d3ae5aa227ffb44f18458e63d0bc6da75055fdfd15be02e0d0

The source bundle contains exact binary-to-source package inventories for
linux/amd64 and linux/arm64, the exact Ubuntu source package versions with
their .dsc checksum sets verified, and the exact Temurin/OpenJDK source
archive verified against Adoptium's published SHA-256. Adoptium release
metadata and the exact temurin-build commit archive(s) referenced by that
metadata are included as build-script source and provenance evidence.
