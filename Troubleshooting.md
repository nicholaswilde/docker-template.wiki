## Restart buildkit
```bash
$ docker ps
CONTAINER ID        IMAGE                           ...  NAMES
75316abfd2e3        moby/buildkit:buildx-stable-1   ...  buildx_buildkit_mybuilder0
$ docker restart buildx_buildkit_mybuilder0
```