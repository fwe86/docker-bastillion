# Corresponding source for the runtime base image

The published image was built from the immutable base image:

eclipse-temurin:21-jre-noble@sha256:db4cf61361c5cea7f09b6bbfecfc909f5be488e00f8fb03a17c4426df1e05a25

The exact platform manifests inspected for package/source mapping were:

- linux/amd64: eclipse-temurin:21-jre-noble@sha256:c862c5db428391582017756c09c9940070d33932830a4f6cc37ac2785077b52e
- linux/arm64: eclipse-temurin:21-jre-noble@sha256:903cf8b36ffe77e6fe81ab99a4cef02abd7afaf37e6c9ca2b4aa7cea3f25730d

Complete corresponding source material collected for the Ubuntu packages
present in both published architectures and for the Eclipse Temurin/OpenJDK
runtime is available without charge through both of these locations:

- OCI/GHCR artifact: ghcr.io/fwe86/docker-bastillion@sha256:ebaa2ed887a52cbdbebfe3fc53abedf838ab51e8ae90102212b9b4f7ac118327
- GitHub Release asset: https://github.com/fwe86/docker-bastillion/releases/download/source-6.0.6-0d7a55519404-db4cf61361c5/docker-bastillion-6.0.6-base-sources-0d7a55519404-db4cf61361c5.tar.gz

Source archive SHA-256:

0952d87c4bf6ba7420e4ad9159b95253c01ddf8783c144e79fcf7b108dad3379

To retrieve the immutable OCI artifact by digest:

oras pull ghcr.io/fwe86/docker-bastillion@sha256:ebaa2ed887a52cbdbebfe3fc53abedf838ab51e8ae90102212b9b4f7ac118327

The source bundle contains exact binary-to-source package inventories for
linux/amd64 and linux/arm64, the exact Ubuntu source package versions with
their .dsc checksum sets verified, and the exact Temurin/OpenJDK source
archive verified against Adoptium's published SHA-256. Adoptium release
metadata and the exact temurin-build commit archive(s) referenced by that
metadata are included as build-script source and provenance evidence.
