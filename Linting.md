My Docker repositories use [yamllint](https://github.com/adrienverge/yamllint) and [hadolint](https://github.com/hadolint/hadolint) to lint the repositories. 

```bash
# Use the Makefile to lint the repository.
$ make lint

# Manually lint
$ yamllint .
$ hadolint Dockerfile
```