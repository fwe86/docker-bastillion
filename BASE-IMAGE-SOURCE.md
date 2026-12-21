# Corresponding source for the runtime base image

The published image was built from the immutable base image:

eclipse-temurin:21-jre-noble@sha256:24993b031606539deb2743c4623a63285995177fcabbf8f99378a241dddab5f7

The exact platform manifests inspected for package/source mapping were:

- linux/amd64: eclipse-temurin:21-jre-noble@sha256:c862c5db428391582017756c09c9940070d33932830a4f6cc37ac2785077b52e
- linux/arm64: eclipse-temurin:21-jre-noble@sha256:903cf8b36ffe77e6fe81ab99a4cef02abd7afaf37e6c9ca2b4aa7cea3f25730d

Complete corresponding source material collected for the Ubuntu packages
present in both published architectures and for the Eclipse Temurin/OpenJDK
runtime is available without charge through both of these locations:

- OCI/GHCR artifact: ghcr.io/fwe86/docker-bastillion@sha256:60eb2d0c9f31db5b47acf037613694e2e8726584cf635afd79a3a0dbfce2ada1
- GitHub Release asset: https://github.com/fwe86/docker-bastillion/releases/download/source-6.0.6-1d3643d61e98-24993b031606/docker-bastillion-6.0.6-base-sources-1d3643d61e98-24993b031606.tar.gz

Source archive SHA-256:

ca9c385ee159646eaf8c17cc0f151cf513cca4edf28cb8a0eaca3d8f3d0685fd

To retrieve the immutable OCI artifact by digest:

oras pull ghcr.io/fwe86/docker-bastillion@sha256:60eb2d0c9f31db5b47acf037613694e2e8726584cf635afd79a3a0dbfce2ada1

The source bundle contains exact binary-to-source package inventories for
linux/amd64 and linux/arm64, the exact Ubuntu source package versions with
their .dsc checksum sets verified, and the exact Temurin/OpenJDK source
archive verified against Adoptium's published SHA-256. Adoptium release
metadata and the exact temurin-build commit archive(s) referenced by that
metadata are included as build-script source and provenance evidence.
