# Verification and maintenance

Run these commands on the device being checked. Do not assume PHONE and TABLET are identical.

## Fish

~~~fish
echo $SHELL
fish --version
fish -n ~/.config/fish/config.fish
type -a backup
~~~

echo $SHELL displays the configured shell path. fish --version reports the version. fish -n checks syntax without executing the configuration. type -a shows command/function resolution.

## Micro

~~~fish
micro --version
cat ~/.config/micro/settings.json
cat ~/.config/micro/bindings.json
~~~

## SSH

~~~fish
whoami
pgrep -a sshd
~~~

The username is device-specific; do not paste it into public documentation.

## Storage and Termux settings

~~~fish
ls -la ~/storage
ls -la ~/storage/shared
ls -la ~/.termux
micro ~/.termux/termux.properties
~~~

Open termux.properties only if the file exists.

## Packages

~~~fish
pkg list-installed
~~~

## Change management

Identify the affected device, inspect the current file, update only the relevant documentation, include complete resulting configuration where appropriate, explain important blocks and commands, mark settings observed only after device verification, remove private values before committing and test commands on the intended platform.
