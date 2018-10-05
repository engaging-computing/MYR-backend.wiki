Welcome to the backend team for MYR! Below is (hopefully) everything you need to get started.

## About the backend  
MYR is built using the MERN stack. MERN stands for [Mongo](https://www.mongodb.com/), [Express](https://expressjs.com/), [React](https://reactjs.org/), and [Node](https://nodejs.org/en/). We use [Mongoose](https://mongoosejs.com/) as an ODM to interact with the database.  

MYR is hosted on a virtual machine at UML. Read more information about the server in the sidebar.

## Getting started  
Prerequisites:  
* Installation of [MYR](https://github.com/isenseDev/MYR)  
* Installation of the [MYR admin portal](https://github.com/jasondkiesling/MYR-admin)


1. Navigate to the parent directory of where your MYR development environment is. Be sure you're in the parent directory of the MYR build. Your paths should end up looking something like /home/user1/MYR/MYR and /home/user1/MYR/MYR-backend.
1. Clone the repo. Run `git clone https://github.com/jasondkiesling/myr-backend.git`.  
1. Install MongoDB using the directions [from Mongo](https://docs.mongodb.com/manual/installation/).  
1. Create an empty folder called public by running `mkdir public` within the MYR-backend.  
1. Navigate to the public folder with `cd public`.  
1. Create an empty folder called myr inside public by running `mkdir myr`.  
1. Create an empty folder called admin inside public by running `mkdir admin`.  
1. Navigate to the MYR folder and run `yarn prod` to build MYR and move it to your new folder.  
1. Navigate to the MYR-admin folder and run `yarn prod` to build the admin portal and move it to your new folder.  
1. If you do not already have NPM, [install NPM](https://www.npmjs.com/get-npm).  
1. Run `npm install` within the MYR backend to install the dependencies.  
1. Add the config file to /config/config.js. Contact Jason for that file.
1. *Coming soon*  Import the default database.    
1. Create a new branch by running `git branch [new-branch-name]` The branch name should reflect your current project. New branches are created for each new project and then deleted after the pull request is approved.  
1. Run `npm start` to start the server or `npm run dev` (this one restarts the server whenever you save a file). Then navigate to http://localhost:1337. Use ctrl + c to stop the server.  
1. Start developing!
