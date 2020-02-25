1. Obtain a server with Ubuntu 18.04.
1. Update all packages to be the latest versions.
1. Restrict SSH access to only authorized users.  
   1. Create a new group via `sudo groupadd sshlogin`.
   1. Add your account to the group via `sudo usermod -a -G sshlogin [username]`.
   1. Edit `/etc/ssh/sshd/config` and add a line saying `AllowGroups sshlogin`.
   1. Restart the SSH server via `sudo systemctl restart sshd`.
   1. BEFORE EXITING SSH, in a new terminal test that your account can still SSH in.
1. Create SSH key and add to GitHub.
1. Clone all 3 repos via SSH.