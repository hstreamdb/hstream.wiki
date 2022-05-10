**If you just want to compile the hstream project, this manual is not for you.**

Build the logdevice:

```sh
cd LogDevice

docker build . -f docker/Dockerfile.builder --tag hstreamdb/logdevice-builder

docker build . -f docker/Dockerfile --tag hstreamdb/logdevice
docker build . -f docker/Dockerfile --tag hstreamdb/logdevice-client --target client
```