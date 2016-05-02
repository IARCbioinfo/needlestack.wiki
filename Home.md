Current strategy to publish a new version:

- change version number in bin/needlestack.r to be written in the VCF
- change version number in needlestack.nf info
- change version number in nextflow.config for the default docker container
- create a new release along with tag name corresponding to the new version

- rename beta branch to next version
- change version number in deploy.sh accordingly