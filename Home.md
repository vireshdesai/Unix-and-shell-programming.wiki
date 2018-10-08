Welcome to the Unix-and-shell-programming wiki!


# NAME
systemd-ask-password-console.service, systemd-ask-password-console.path, systemd-ask-password-wall.service, systemd-ask-password-wall.path - Query the user for system passwords on the console and via wall

 # SYNOPSIS
systemd-ask-password-console.service
systemd-ask-password-console.path
systemd-ask-password-wall.service
systemd-ask-password-wall.path
DESCRIPTION
systemd-ask-password-console.service is a system service that queries the user for system passwords (such as hard disk encryption keys and SSL certificate passphrases) on the console. It is intended to be used during boot to ensure proper handling of passwords necessary for boot. systemd-ask-password-wall.service is a system service that informs all logged in users for system passwords via wall(1). It is intended to be used after boot to ensure that users are properly notified.
See the developer documentation[1] for more information about the system password logic.
Note that these services invoke systemd-tty-ask-password-agent(1) with either the --watch --console or --watch --wall
# options
# id
Specify an identifier for this password query. This identifier is freely choosable and allows recognition of queries by involved agents. It should include the subsystem doing the query and the specific object the query is done for. Example: "--id=cryptsetup:/dev/sda5".
![](https://preview.ibb.co/hCiOG9/IMG_20181008_212627.jpg)

 # timeout
Specify the query timeout in seconds. Defaults to 90s. A timeout of 0 waits indefinitely.