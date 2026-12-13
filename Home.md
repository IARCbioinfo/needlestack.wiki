# Needlestack versions and releases

## Using Needlestack

- **[v1.0](https://github.com/IARCbioinfo/needlestack/tree/v1.0)** is the version specified for somatic variant calling in the Supplementary Methods of the [2020 paper](https://doi.org/10.1093/nargab/lqaa021).
- **[v1.1](https://github.com/IARCbioinfo/needlestack/tree/v1.1)** uses the original Nextflow DSL1 and R pipeline. To reproduce an analysis, pin both the project revision and a compatible Nextflow installation. See the [v1.1 guide](https://github.com/IARCbioinfo/needlestack/blob/v1.1/README.md).
- **[v2 development branch](https://github.com/IARCbioinfo/needlestack/tree/codex/native-cli)** provides `needlestack call` and `needlestack annotate`. Nextflow is optional. Start with the [TP53 example](https://github.com/IARCbioinfo/needlestack/blob/codex/native-cli/README.md#try-it-on-tp53) and read the [migration guide](https://github.com/IARCbioinfo/needlestack/blob/codex/native-cli/USAGE.md#moving-from-v1) before replacing the old pipeline.

Check [GitHub Releases](https://github.com/IARCbioinfo/needlestack/releases) for published versions.

## Preparing a v2 release

Follow the [release checklist in the source tree](https://github.com/IARCbioinfo/needlestack/blob/codex/native-cli/RELEASING.md) for the revision you intend to release. CMake supplies the version for the executable and the VCF header. CI tests the executable and builds a local image on branch pushes and pull requests.

For v2, publishing a **stable GitHub release** tagged `vX.Y.Z` starts the [Docker Hub workflow](https://github.com/IARCbioinfo/needlestack/blob/codex/native-cli/.github/workflows/dockerhub.yml). It checks the binary version and pushes the tested Linux AMD64 image to [Docker Hub](https://hub.docker.com/r/iarcbioinfo/needlestack/tags) as `iarcbioinfo/needlestack:vX.Y.Z`. Drafts, prereleases and tag pushes alone do not publish an image. Use the version tag or digest for v2. The `latest` tag stays on the historical image.

The [2017 release procedure](https://github.com/IARCbioinfo/needlestack/wiki/Releases-v1) describes the earlier branch structure and deployment scripts. Keep it for reference when tracing historical releases.
