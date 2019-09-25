Securing SSH - https://www.a2hosting.com/kb/getting-started-guide/accessing-your-account/disabling-ssh-logins-for-root
in the etc/ssh/sshd.config file alter #PermitRootLogin yes to no and add #AllowUsers sudojoseph this makes it so that you can no longer ssh into the root user but adds the ability to ssh into the alternative user because other wise it would make it impossible to log in.

Linux File Permissions

