DBdeployer sources variables in the following order:

1. Global File (`/etc/dbdeployer/config.sh`)

2. Optionally, if `allow_config_override` is set to true in the config file the file `~/.dbdeployer` will be sourced after the global config

3. Command line parameters always are applied last and will be the value that is used for a set parameter even if one exists in the global or user config