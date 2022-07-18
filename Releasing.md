```
#on linux x86, with docker

tagtobuild=agoric-upgrade-6
VERSION=$tagtobuild make distclean build-reproducible
docker buildx build --platform linux/amd64,linux/arm64/v8 --tag agoric/ag0:$tagtobuild --file Dockerfile --push .

```