**If you just want to compile the hstream project, this manual is not for you.**

Build the logdevice:

```sh
git clone git@github.com:hstreamdb/LogDevice.git
cd LogDevice

docker build . -f docker/Dockerfile.builder --tag hstreamdb/logdevice-builder

docker build . -f docker/Dockerfile --tag hstreamdb/logdevice
docker build . -f docker/Dockerfile --tag hstreamdb/logdevice-client --target client
```

All other dependencies are under `docker-haskell/dockerfiles`

```
git clone git@github.com:hstreamdb/docker-haskell.git
```

The main dockerfile of `hstreamdb/haskell` is under `docker-haskell/Dockerfile`

Any updating push to `release` branch will auto release the image by github ci. An `./gen_checksum.sh` may require after the image is pushed.