# Windows integration: SSHFS-Win and WinFsp

## Existing workflow

The previously established Windows setup uses Windows 11, WinFsp, SSHFS-Win, a mapped T: drive for Termux HOME, a PowerShell mount script and a Scheduled Task intended to attempt mounting at logon. The script includes a retry/wait check for phone SSH availability.

The exact current PowerShell script and Task Scheduler XML were not included in the portable Termux archive. This page documents the known architecture, not an unverified replacement script.

## Dependency chain

1. PHONE must be awake and connected to the network.
2. Termux must be open and Fish interactive startup must have started sshd, or the server must be started manually.
3. Windows must reach PHONE and its SSH port.
4. SSH authentication must succeed.
5. SSHFS-Win and WinFsp must work.
6. The PowerShell mount process must complete.

A Windows logon task may run before the phone is available. A retry loop cannot guarantee success if Android suspends Termux or the phone remains offline.

## Requested unavailable-server message

~~~text
Termux SSH Server is not running, open Termux and run sshd
~~~

The mount script should distinguish server/connection failure from authentication or filesystem errors. Do not report every mount failure as an SSH server being stopped.

## Mount scope

The existing workflow mounted Termux HOME as T:. A narrower everyday mount, such as ~/projects or ~/scripts, was recommended to reduce accidental exposure of private configuration. Keep ~/.ssh, ~/.config, ~/.cache and ~/.local under Termux control unless access is specifically reviewed.
