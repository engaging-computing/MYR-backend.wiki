-Get a server with Ubuntu 18.04 LTS
-Create an account in your name
--`sudo adduser [username]`
--`sudo usermod -aG sudo [username]`
-Log in with your user account
-Delete the previous temporary account
-Create an app user
--`sudo adduser app`
--`sudo usermod -aG sudo app`
---Sudo is only on the app account to setup the system

-Install NVM
--https://github.com/creationix/nvm
---Follow prompts
----`nvm install 10.9.0`
----`nvm use 10.9.0`

-Install yarn
--https://yarnpkg.com/lang/en/docs/install/#debian-stable
