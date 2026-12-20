# Termux filesystem

## Main directories

| Path | Purpose |
|---|---|
| $HOME | Termux user's private home directory |
| $PREFIX | Termux package installation prefix |
| ~/.config/fish/ | Fish configuration |
| ~/.config/micro/ | Micro editor configuration |
| ~/.ssh/ | SSH configuration, host records and authorized public keys |
| ~/.termux/ | Termux app-level configuration |
| ~/scripts/ | User-maintained command-line scripts |
| ~/storage/shared/ | Android shared-storage link |
| ~/storage/downloads/ | Android Downloads link |

Typical Termux paths on Android are:

~~~text
/data/data/com.termux/files/home
/data/data/com.termux/files/usr
~~~

Use environment variables rather than hardcoding these paths in portable scripts.

## Enable shared storage

Run inside Termux:

~~~fish
termux-setup-storage
~~~

Android requests storage permission. Grant it if Termux needs access to shared storage locations exposed by Android.

Verify the links:

~~~fish
ls -la ~/storage
~~~

Common links include shared and downloads. This command does not grant unrestricted access to other apps' private data.

## Filesystem handling rules

- Keep SSH private keys inside Termux's private home, not shared storage.
- Avoid exposing the entire home directory to Windows unless necessary.
- Prefer a narrow working-directory mount, such as projects, for routine access.
- Keep .ssh, sensitive .config, .cache and .local under Termux control.
- Never blindly copy one device's entire home directory over another device's home.
