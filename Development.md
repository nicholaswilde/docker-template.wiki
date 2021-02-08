1. Create a new repository using this repository as a [template](https://docs.github.com/en/github/creating-cloning-and-archiving-repositories/creating-a-repository-from-a-template). Make sure the repo name is in the form `docker-<app name>` so that the [ci github action](https://github.com/nicholaswilde/docker-template/blob/main/.github/workflows/ci.yaml) can property extract the docker image name.
2. Update the `make.env` with the appropriate variables.
3. Rename the `Dockerfile.alpine` or `Docker.ubuntu` files to `Dockerfile` depending on which base image you'd like to use. Delete the one that is not used.
4. Develop the `Dockerfile`.
5. Use `make checksum` to get the checksum of the downloaded package file. The URL in the Makefile may need to be updated depending on the app. Add the checksum to the `make.env` file and the `Dockerfile`. **Note:** the target will still produce a checksum even if the URL doesn't exist.
5. Use `make build` and `make all` to build the image.
6. Use `make load` to load the image to your cache.
7. Use `make run` to run the image. You may use <kbd>Ctrl</kbd> + <kbd>c</kbd> or <kbd>Ctrl</kbd> + <kbd>z</kbd> to stop the image. Because the image is started using `make`, the container might not stop correctly. You may use `make stop` to stop the container.
8. Use `make stop` to stop the container if it's running the in background.
