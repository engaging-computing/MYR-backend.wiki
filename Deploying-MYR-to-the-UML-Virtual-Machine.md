Parts of MYR are currently being hosted on a virtual machine in the UMass Lowell data center. Follow the below instructions to deploy updates.

## Updating MYR:    
-Connect to the [UML VPN](https://www.uml.edu/IT/Services/Get-connected/Remote-Access/) or be connected to the on-campus network.  
--Note: The student wireless is not on-campus. Only the VPN and certain wired connections can connect to the server via SSH.  
-SSH into the MYR server. The IP address is 10.91.77.39.  
--If you do not currently have your own account, contact Jason for access.  
-Switch to the MYR directory with `cd /home/app/MYR/`  
-Switch users to the deployment user with `su app`.  
--*For security logging reasons, it is impossible to login directly with this account.*  
-Pull the updates from the repo with `git pull`.  
-Build MYR and move it to the express router with `yarn prod`.  
-Restart the backend with the below directions.

## MYR Backend Updates:  
-Connect to the [UML VPN](https://www.uml.edu/IT/Services/Get-connected/Remote-Access/) or be connected to the on-campus network.  
--Note: The student wireless is not on-campus. Only the VPN and certain wired connections can connect to the server via SSH.  
-SSH into the MYR server. The IP address is 10.91.77.39.  
--If you do not currently have your own account, contact Jason for access.  
-Switch to the MYR backend directory with `cd /home/app/MYR-backend/`  
-Switch users to the deployment user with `su app`.  
--*For security logging reasons, it is impossible to login directly with this account.*  
-Pull the updates from the repo with `git pull`.  
--This will require a github username and password with access to the repo due to it being a private repo. Enter your own github login information here.  
-Ensure all dependencies are up to date by running `npm install`.  
-Restart the backend with the below directions.


## Restarting the MYR Backend:
-Connect to the [UML VPN](https://www.uml.edu/IT/Services/Get-connected/Remote-Access/) or be connected to the on-campus network.  
--Note: The student wireless is not on-campus. Only the VPN and certain wired connections can connect to the server via SSH.  
-SSH into the MYR server. The IP address is 10.91.77.39.  
--If you do not currently have your own account, contact Jason for access.  
-Switch users to the deployment user with `su app`.  
--*For security logging reasons, it is impossible login directly with this account.*  
--If you do not know the password to this account contact Jason.  
-Run the command `pm2 ls`. This will list all processes running via the process manager.  
--There should only be a process called 'npm' and another called "pm2-slack".  
---If there is more than these processes, stop what you are doing.
-Run the command `pm2 restart npm` to restart the backend.  
