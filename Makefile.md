My Docker repositories use a [Makefile](https://www.gnu.org/software/make/manual/make.html) to perform common commands.

⚠️ The repos are currently being converted over to using [task](./Taskfile) because of its user friendliness.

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

See [Troubleshooting](./Troubleshooting#publishing)
