## Restart buildkit
Often times when coming back to a docker build, the buildkit container needs to be restarted for some reason.
```bash
------                                                                                                                                                                                                             
 > [base 4/4] RUN   echo "**** install packages ****" &&   apk add --no-cache     wget=1.21.1-r1     gzip=1.10-r1:
#9 0.139 container_linux.go:367: starting container process caused: process_linux.go:340: applying cgroup configuration for process caused: mkdir /sys/fs/cgroup/blkio/buildkit: no such file or directory
------
```
To fix this, run the following command to get the container name and then manually restart the container.
```bash
$ docker ps
CONTAINER ID        IMAGE                           ...  NAMES
75316abfd2e3        moby/buildkit:buildx-stable-1   ...  buildx_buildkit_mybuilder0
$ docker restart buildx_buildkit_mybuilder0
```

## Alpine Packages
Hadolint recommends that the package version be pinned ([DL3018](https://github.com/hadolint/hadolint/wiki/DL3018)). However, Alpine repositories don't keep older version of packages and so building older versions of Docker images may give errors. To solve these errors, the package versions need to be updated.

There are multiple ways to get the package version.
1. Use the [online database](https://pkgs.alpinelinux.org/packages) to lookup the package version.
2. Use the error output to get the latest version of the package.
3. Launch a shell of the Alpine base image.
```bash
$ docker run --rm -it alpine:3.13.1 /bin/ash
$ apk policy <package name>
```
4. Alternatively, you can get the package version directly.
```bash
$ docker run --rm -it alpine:3.13.1 /bin/ash -c "apk update && apk policy <package name>"
...
<package name> policy:
  1.21.1-r1:
...
```
Make sure `alpine:3.13.1` is replaced with the base image version that you're using.