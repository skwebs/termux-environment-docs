# Micro terminal editor

Micro is the preferred terminal text editor. The PHONE snapshot reports version 2.0.15.

## Settings file

Path: ~/.config/micro/settings.json

Observed content:

~~~json
{
    "mkparents": true
}
~~~

mkparents tells Micro to create missing parent directories when saving a file to a path whose parent directory does not yet exist.

## Key bindings file

Path: ~/.config/micro/bindings.json

Observed content:

~~~json
{}
~~~

The empty object means this file defines no custom key bindings.

## Open the settings

~~~fish
micro ~/.config/micro/settings.json
micro ~/.config/micro/bindings.json
~~~

Micro is the selected editor for this environment. These instructions do not use Nano.
