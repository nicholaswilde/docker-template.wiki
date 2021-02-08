My Docker repositories use [Snyk](https://snyk.io/) to test and monitor the security of the images.

Test the built image. Make sure the image exist in your cache by running `make load`.

``` bash
$ make test
```

Start monitoring the image with Snyk. Make sure you're logged into Snyk in your command line environment.

``` bash
$ make monitor
```
