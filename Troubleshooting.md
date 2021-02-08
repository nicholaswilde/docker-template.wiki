## Restart buildkit
```bash
$ docker ps
CONTAINER ID        IMAGE                           ...  NAMES
75316abfd2e3        moby/buildkit:buildx-stable-1   ...  buildx_buildkit_mybuilder0
$ docker restart buildx_buildkit_mybuilder0
```

## Alpine Packages
Hadolint recommends that the package version be pinned ([DL3018](https://github.com/hadolint/hadolint/wiki/DL3018)). However, Alpine repositories don't keep older version of packages and so building older versions of Docker images may give errors. To solve these errors, the package versions need to be updated. There are multiple ways to get the package version.
1. Use the [online database](https://pkgs.alpinelinux.org/packages) to lookup the package version.
2. Use the error output to get the latest version of the package.
3. Launch a shell of the Alpine base image and run `apk policy <package name>`.