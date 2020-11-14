You can configure a few settings of `aws-profile` using yaml config file (default at `~/.aws-profile/config.yaml`):

- `highlightColor`: row selection color used when displaying selection in `set`, `export` and `set-region` commands.
    - Possible values: `black`, `red`, `green`, `yellow`, `blue`, `magenta`, `cyan`, `white`
    - Default: `green`
- `regions`: list of regions available for selection in `set-region` command.
    - Default: all available AWS regions

A sample config file can be found at `./configs/sample-config.yaml`
