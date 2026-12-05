# Corresponding source for the runtime base image

The published image was built from the immutable base image:

eclipse-temurin:21-jre-noble@sha256:d8c4be3c3bfbb003cf84ce7ad32dd73533cee8f21bd8a0a1f9a38eaddcdfd443

The exact platform manifests inspected for package/source mapping were:

- linux/amd64: eclipse-temurin:21-jre-noble@sha256:4f118fe06b935715b14d033eeb156ceaf9cbd5707ef6d0d668aa9c9159f8a5ef
- linux/arm64: eclipse-temurin:21-jre-noble@sha256:25a91951d0d1baa17329ed6989a83e802dea0dda7a4655c6004b820aadefb269

Complete corresponding source material collected for the Ubuntu packages
present in both published architectures and for the Eclipse Temurin/OpenJDK
runtime is available without charge through both of these locations:

- OCI/GHCR artifact: ghcr.io/fwe86/docker-bastillion@sha256:0c7b3c88fdc5fea5c7962f98fc2cfd9287f84681265d4c4f55de6e7255b7d1d8
- GitHub Release asset: https://github.com/fwe86/docker-bastillion/releases/download/source-6.0.5-f7eeba6326c7-d8c4be3c3bfb/docker-bastillion-6.0.5-base-sources-f7eeba6326c7-d8c4be3c3bfb.tar.gz

Source archive SHA-256:

c88d5171367c79c2fecf98b5bdd9c2fcd6cece32baab3a79a5f3700d38d43366

To retrieve the immutable OCI artifact by digest:

oras pull ghcr.io/fwe86/docker-bastillion@sha256:0c7b3c88fdc5fea5c7962f98fc2cfd9287f84681265d4c4f55de6e7255b7d1d8

The source bundle contains exact binary-to-source package inventories for
linux/amd64 and linux/arm64, the exact Ubuntu source package versions with
their .dsc checksum sets verified, and the exact Temurin/OpenJDK source
archive verified against Adoptium's published SHA-256. Adoptium release
metadata and the exact temurin-build commit archive(s) referenced by that
metadata are included as build-script source and provenance evidence.
