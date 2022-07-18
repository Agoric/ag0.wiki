```
#on linux x86, with docker
#manually patch the makefile to add darwin/arm64/v8 to the build args for build-reproducible


tagtobuild=agoric-upgrade-6
VERSION=$tagtobuild make distclean build-reproducible
docker buildx build --platform linux/amd64,linux/arm64/v8 --tag agoric/ag0:$tagtobuild --file Dockerfile --push .
```