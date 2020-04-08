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
1. Add MYR firebase key config file.
1. Install yarn.
1. Run `yarn install` or `npm install` for all repos.
1. Install MongoDB.
1. Install pm2 `npm install pm2@latest -g`.
1. In the MYR-backend directory, run `pm2 start npm --name "MYR Beta Server" -- start`.
1. Install Nginx.
1. Add Nginx configuration.
1. Add SSL files.
1. Restart Nginx.
1. Run `pm2 startup` to get command to have pm2 run on boot.
1. Run `pm2 save` to save config.