Welcome to the backend team for MYR! Below is (hopefully) everything you need to get started.

## About the backend  
MYR is built using the MERN stack. MERN stands for [Mongo](https://www.mongodb.com/), [Express](https://expressjs.com/), [React](https://reactjs.org/), and [Node](https://nodejs.org/en/). We use [Mongoose](https://mongoosejs.com/) as an ODM to interact with the database.  

MYR is hosted on a virtual machine at UML. Read more information about the server in the sidebar.

## Getting started  
Prerequisites:  
* Installation of [MYR](https://github.com/engaging-computing/MYR)  
* (Optional) Installation of [MYR admin portal](https://github.com/engaging-computing/MYR-admin)

Install Docker
* MYR backend uses a docker container to run the application
* You can install [desktop application](https://www.docker.com/get-started) (Recommended) or [docker engine](https://docs.docker.com/engine/install/) and [docker-compose](https://docs.docker.com/compose/)
    * If you are on windows, you have to enable WSL2 for docker desktop

Steps
1. Fork backend repository from Engaging-Computing page.
1. Navigate to the parent directory of where your MYR development environment is. 
1. Clone the repository by running these commands
    1. Make sure to clone them onto same parent directory as your frontend and/or admin.
``` 
    git clone https://github.com/[your-username]/myr-backend.git
    cd MYR-backend
    git remote add upstream https://github.com/engaging-computing/MYR-backend.git
```  
Create Following folders inside the repository
1. Use nvm v12.18.2
1. If you do not already have NPM, [install NPM](https://www.npmjs.com/get-npm).  
1. Run `npm install` within the MYR backend to install the dependencies. 
1. Make a copy of .env.example and rename it to `.env`.
1. Update `.env` to include your OAuth2 key.  
1. You can start running the backend by running `docker-compose up`
1. You can close or exit the backend anytime with `Ctrl + C`
1. Start developing!
