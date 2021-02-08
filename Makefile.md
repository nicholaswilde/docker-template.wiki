My Docker repositories use a [Makefile](https://www.gnu.org/software/make/manual/make.html) to perform common commands.

## make.env

The `Makefile` uses the `make.env` file to pass arguments to the `make` targets.

## Helper Targets
```bash
# List the Makefile variables
$ make vars

# List the Makefile targets
$ make help
```

## Troubleshooting
Most issues with the `Makefile` are because the command lines underneath the target are not prefixed with <kbd>Tab</kbd>. See [reference](https://stackoverflow.com/a/2131227/1061279).