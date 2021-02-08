## Restart buildkit
```bash
$ docker ps
CONTAINER ID        IMAGE                           COMMAND                  CREATED             STATUS              PORTS                             NAMES
75316abfd2e3        moby/buildkit:buildx-stable-1   "buildkitd"              5 weeks ago         Up 20 hours                                           buildx_buildkit_mybuilder0
$ docker restart buildx_buildkit_mybuilder0
```