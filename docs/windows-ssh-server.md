# Windows 11 OpenSSH server setup

This chapter configures Windows to accept SSH/SFTP connections. Run administrative commands only in an elevated PowerShell window.

## 1. Check OpenSSH components

Open PowerShell as Administrator:

~~~powershell
Get-WindowsCapability -Online | Where-Object Name -like 'OpenSSH*'
~~~

Inspect the State values and install only missing components.

## 2. Install OpenSSH Client and Server

~~~powershell
Add-WindowsCapability -Online -Name OpenSSH.Client~~~~0.0.1.0
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
~~~

The client is used to connect outward. The server accepts connections from PHONE and TABLET.

## 3. Start and configure the SSH server

~~~powershell
Start-Service sshd
Set-Service -Name sshd -StartupType Automatic
Get-Service sshd
~~~

The first command starts the server now. The second enables automatic startup with Windows. The third verifies service state.

## 4. Check the firewall rule

~~~powershell
Get-NetFirewallRule -Name OpenSSH-Server-In-TCP -ErrorAction SilentlyContinue
~~~

OpenSSH setup normally creates an inbound rule for TCP port 22. If it is missing, create a narrowly scoped rule for the trusted Private profile:

~~~powershell
New-NetFirewallRule -Name OpenSSH-Server-In-TCP -DisplayName "OpenSSH Server (sshd)" -Enabled True -Direction Inbound -Protocol TCP -Action Allow -LocalPort 22 -Profile Private
~~~

Review existing rules before creating a duplicate. Do not create a broad Public-profile rule.

## 5. Verify the listener

~~~powershell
Get-NetTCPConnection -LocalPort 22 -State Listen
~~~

If there is no listener, check the service:

~~~powershell
Get-Service sshd
~~~

## 6. Find the Windows username and LAN address

~~~powershell
whoami
ipconfig
~~~

Use the active Wi-Fi/Ethernet adapter's IPv4 address. Keep the actual username and address private.

## 7. Connect from Termux

From PHONE or TABLET:

~~~fish
ssh WINDOWS_USERNAME@WINDOWS_LAN_IP
sftp WINDOWS_USERNAME@WINDOWS_LAN_IP
~~~

Windows OpenSSH normally uses port 22. Specify -p for SSH or -P for SFTP only if the server uses a non-default port.

## 8. Security

- Allow inbound SSH only on trusted private networks.
- Use key authentication after testing it.
- Do not expose SSH through router port forwarding without a separately reviewed remote-access design.
- Keep Windows OpenSSH updated.
- Back up sshd_config before changing it and validate configuration after changes.

## References

- [Microsoft Learn: Install OpenSSH Server](https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh_install_firstuse)
- [Microsoft Learn: Troubleshoot OpenSSH and Windows Firewall](https://learn.microsoft.com/en-us/troubleshoot/windows-server/system-management-components/troubleshoot-openssh-windows-firewall-port22)
