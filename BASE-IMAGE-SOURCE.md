# Corresponding source for the runtime base image

The published image was built from the immutable base image:

eclipse-temurin:21-jre-noble@sha256:5112224de7021c323cbd1ba750c49c4366525aaa91d0b24ce8fe8708f78e4600

The exact platform manifests inspected for package/source mapping were:

- linux/amd64: eclipse-temurin:21-jre-noble@sha256:8db872730425856454738752cb4e44f6e7bbc8d61f888dbf2c3dbdaede71a505
- linux/arm64: eclipse-temurin:21-jre-noble@sha256:6fff4213e68fff26ba2b4fb2768e6c7e0649b1bf462887f55716bb600974fe09

Complete corresponding source material collected for the Ubuntu packages
present in both published architectures and for the Eclipse Temurin/OpenJDK
runtime is available without charge through both of these locations:

- OCI/GHCR artifact: ghcr.io/fwe86/docker-bastillion@sha256:fd5db74f4c085d53e7d206bc0e50267946cd80ef299a523b2763a01ded257acf
- GitHub Release asset: https://github.com/fwe86/docker-bastillion/releases/download/source-6.0.5-a1c7bb90277c-5112224de702/docker-bastillion-6.0.5-base-sources-a1c7bb90277c-5112224de702.tar.gz

Source archive SHA-256:

7222dea26236a0850a8c2404f67532c5c7134f31f78df8a37ffab9784279d3eb

To retrieve the immutable OCI artifact by digest:

oras pull ghcr.io/fwe86/docker-bastillion@sha256:fd5db74f4c085d53e7d206bc0e50267946cd80ef299a523b2763a01ded257acf

The source bundle contains exact binary-to-source package inventories for
linux/amd64 and linux/arm64, the exact Ubuntu source package versions with
their .dsc checksum sets verified, and the exact Temurin/OpenJDK source
archive verified against Adoptium's published SHA-256. Adoptium release
metadata and the exact temurin-build commit archive(s) referenced by that
metadata are included as build-script source and provenance evidence.
