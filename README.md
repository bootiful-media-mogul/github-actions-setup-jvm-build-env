# setup-jvm-build-env
a github action to setup a jvm-centric build for all jvm services in this organization

Apps set `pin_versions: 'true'`.
The action then reads `versions.properties` from `bootiful-media-mogul/pipeline` and puts each pinned library version, and `-Pci`, into `MAVEN_ARGS`, so `./mvnw` builds against exactly those versions and fails on any snapshot.
The versions it used are written to the job summary.
Libraries leave `pin_versions` unset.
