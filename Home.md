# Needlestack versions and releases

## Needlestack 2.0.0

[Download v2.0.0](https://github.com/IARCbioinfo/needlestack/releases/tag/v2.0.0) · [Build from source](https://github.com/IARCbioinfo/needlestack/blob/v2.0.0/README.md#quick-start) · [User guide](https://github.com/IARCbioinfo/needlestack/blob/v2.0.0/USAGE.md) · [Moving from v1](https://github.com/IARCbioinfo/needlestack/blob/v2.0.0/USAGE.md#moving-from-v1)

Use `needlestack call` for indexed BAM or CRAM files and `needlestack annotate` for a multi-sample VCF or BCF with allele depths. Both commands run without R or Nextflow. To [parallelise an analysis](https://github.com/IARCbioinfo/needlestack/blob/v2.0.0/USAGE.md#parallel-execution), divide the genomic intervals and keep the full cohort together in each job.

The [Docker Hub image](https://hub.docker.com/r/iarcbioinfo/needlestack/tags?name=v2.0.0) includes Needlestack and bcftools for Linux AMD64. Specify the version. The Docker tag `latest` points to the historical pipeline.

```sh
docker run --rm --platform linux/amd64 iarcbioinfo/needlestack:v2.0.0 needlestack --version
```

## Run the TP53 example

Start in an empty directory with Git and Docker installed. This example pins both the [1000 Genomes test data](https://github.com/mfoll/NGS_data_test/tree/dc302c0ba5757c0c712dd7f962b85cf2d44b6727/1000G_CEU_TP53) and the [published image](https://github.com/IARCbioinfo/needlestack/actions/runs/50008365274). It mounts the 93 exomes and reference read-only and writes the indexed VCF to `results/`.

```sh
git init -q example-data
git -C example-data fetch --depth 1 https://github.com/mfoll/NGS_data_test.git \
  dc302c0ba5757c0c712dd7f962b85cf2d44b6727
git -C example-data checkout -q --detach FETCH_HEAD

image=iarcbioinfo/needlestack@sha256:7eced0951e4bda79bacdc364e316e6e32c14695081c2c2aa9d11675f252290bc
docker run --rm --platform linux/amd64 "$image" needlestack --version
mkdir -p results
docker run --rm --platform linux/amd64 --user "$(id -u):$(id -g)" \
  -v "$PWD/example-data/1000G_CEU_TP53:/input:ro" -v "$PWD/results:/out" \
  "$image" sh -ec '
    needlestack call -t 4 -f /input/17.fasta.gz -L /input/TP53_all.bed \
      -o /out/tp53.vcf.gz /input/BAM/*.bam
    bcftools index /out/tp53.vcf.gz
    bcftools view -H -f PASS /out/tp53.vcf.gz | cut -f 1-7
  '
```

Expect **11 PASS records**. The summary on stderr reports 7,148 positions and 65 fits. To see the three carriers of the T>C substitution at position 7,578,210, run the following command in the same shell.

```sh
docker run --rm --platform linux/amd64 -v "$PWD/results:/out:ro" "$image" \
  bcftools query -r 17:7578210-7578210 -i 'GT="alt"' \
  -f '[%SAMPLE\t%GT\t%FT\t%DP\t%AO\t%AF\t%QVAL\n]' /out/tp53.vcf.gz
```

You should see NA07357 (18 of 41 reads), NA12413 (94 of 207) and NA12763 (19 of 54). The [worked example](https://github.com/IARCbioinfo/needlestack/blob/v2.0.0/README.md#try-it-on-tp53) shows how to plot the site. See [fit diagnostics](https://github.com/IARCbioinfo/needlestack/blob/v2.0.0/USAGE.md#fit-diagnostics) to interpret warnings in the run summary.

## Reproducing a v1 analysis

- [v1.0](https://github.com/IARCbioinfo/needlestack/tree/v1.0) is the version specified for somatic variant calling in the supplementary methods of the [2020 paper](https://doi.org/10.1093/nargab/lqaa021).
- [v1.1](https://github.com/IARCbioinfo/needlestack/tree/v1.1) uses the Nextflow DSL1 and R pipeline. Pin the project revision and a compatible Nextflow installation. See the [v1.1 guide](https://github.com/IARCbioinfo/needlestack/blob/v1.1/README.md) and [compatibility notes](https://github.com/IARCbioinfo/needlestack/blob/v2.0.0/LEGACY.md).

The v2 option `--legacy-model` restores v1.1 statistical defaults. It retains v2 read counting and pair classification. Check [which changes affect calls](https://github.com/IARCbioinfo/needlestack/blob/v2.0.0/CHANGELOG.md#changes-that-can-affect-calls) before comparing analyses.

## Preparing a release

Follow [RELEASING.md](https://github.com/IARCbioinfo/needlestack/blob/master/RELEASING.md) for the revision you intend to release. Confirm that the executable, VCF header and image report the same version. Check CI on the merged commit before tagging.

Publishing a stable GitHub release tagged `vX.Y.Z` starts the [Docker Hub workflow](https://github.com/IARCbioinfo/needlestack/actions/workflows/dockerhub.yml). Tag pushes, drafts and prereleases do not publish an image. Verify the digest and source revision on Docker Hub, then run the example above with the new digest and compare it with the tagged source build. Record the platform, digest and tested command in the release notes.

The [2017 release procedure](https://github.com/IARCbioinfo/needlestack/wiki/Releases-v1) documents the old branches and deployment scripts.
