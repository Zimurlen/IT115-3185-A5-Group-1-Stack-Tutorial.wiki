# How to build a MERN Stack on Ubuntu 18.04 LTS

## Intro:
A MERN stack is a combination of four technologies: 
Mongo DB, Express JS, React JS, and Node JS
This is one of the most relevant stacks in the world and is growing fast in popularity every day, acquiring many developers around the globe in a huge community. The main thing with a MERN stack is that you will be working with JavaScript.
**Front End**
_React JS:_ A JavaScript front-end library for building user interfaces. Maintained by Facebook.
**Server Tier**
_Express JS:_ A structured base designed to develop web applications and APIs.
_Node JS:_ A JavaScript runtime environment built on Chrome’s V8 JS engine.
**Database Tier**
_Mongo DB :_ A document-based, open-source NoSQL database that provides scalability and flexibility.
There is another stack very similar to MERN called MEAN, which is almost the same but uses Angular instead of React.

# Creating a VM instance with GCP
1. Log in to Google Cloud Platform and click on the console button in the top navigation bar.   
2. Navigate to the Compute Engine (upper left hand nav brings up a sidebar)
3. Choose VM instances
4. Click Create
5. Create an instance:
a. Name: name the instance (lowercase, no spaces)
b. Region: select a local region (ex: us-west1(Oregon))
c. Machine configuration:
> Series: E2
> Machine Type: e2-micro
d. Boot disk: 
> Operating System: Ubuntu
> Version: Ubuntu 18.04 LTS
> Boot disk type: Standard persistent disk
e. Firewall: check the boxes for Allow HTTP & HTTPS traffic.
Note: Servers should generally be running a LTS build rather than a x.10 build. 
f. Click Create: this will take you back to the VM instances screen where your server will be starting.

6. Once there is a green check box next to your new instance, click SSH to enter the web interface.
Note: If you get this screen below, click “Connect without Identity-Aware Proxy” to launch Ubuntu Server.

7. The web interface to your server will be a pop-up.  
Tip: check your pop-up blocker if you don’t see the window with the command line.

# Installing MERN Stack on Ubuntu 18.04(condensed version)

### Install MongDB and Node.js

1. First update your package manager lists, upgrade any installed packages, delete any that are no longer required, install MongoDB, and install Node.js.

In the web interface, on the command line, start by entering the following code:
`sudo apt update && sudo apt upgrade -y && sudo apt autoremove -y && wget -qO - https://www.mongodb.org/static/pgp/server-4.2.asc | sudo apt-key add - && echo "deb [ arch=amd64,arm64 ] https://repo.mongodb.org/apt/ubuntu bionic/mongodb-org/4.2 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-4.2.list && sudo apt update && sudo apt install mongodb-org -y && sudo curl -sL https://deb.nodesource.com/setup_12.x | sudo -E bash - && sudo apt install nodejs -y
`

### Install React.js
2. You now need superuser privilege to install React.js.

`sudo -i`

3. Use npx (a tool to execute Node.js packages) to create a React.js app. This will take a few minutes.

`sudo npx create-react-app final && cd final`



### Express.js

4. Make a folder called “backend” and install Express.js and some other things.

`sudo mkdir backend && cd backend && sudo npm init -y && sudo npm install express cors mongoose dotenv `


5. Navigate back to the final directory.

`cd ..`


# Longer Version of MERN Stack 

1. Before installing MongoDB run these command lines to make sure you are up to date:

`sudo apt update `

`sudo apt upgrade -y`

2. Use this command to remove any unused files to free up disk space:

`sudo apt autoremove -y`


### Install MongoDB

3. Import public key used by package management system:

`wget -qO - https://www.mongodb.org/static/pgp/server-4.4.asc | sudo apt-key  add -`
	
The line should be completed with OK.

4. Create a list file for MongDB(command line for Ubuntu 18.04).

`echo "deb [ arch=amd64,arm64 ] https://repo.mongodb.org/apt/ubuntu bionic/mongodb-org/4.4 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-4.4.list`

5. Reload your local package using this command:

`sudo apt-get update`

6. Install the latest stable version of MongoDB packages:

`sudo apt-get install -y mongodb-org`


### Install Node.js

7. Reload your local package index:

`sudo apt-get update`

8. To retrieve the  installation script for Node.js v12x:


`curl -sL https://deb.nodesource.com/setup_12.x -o nodesource_setup.sh `

Optional: To inspect the content of the script 
(There will be “ NODENAME="Node.js 12.x" ” line listed): 

	`nano nodesource_setup.sh`     
  
	Press Ctrl + X to exit.


9. To run  the setup script under Nodesource:
	
`sudo bash nodesource_setup.sh`

10. You can install node.js package using this line (It will take a couple minutes):
	
`sudo apt install nodejs -y`

11. To check which version you installed (as of 12/3/2020 it should be v12.20.0):

`nodejs -v`


### Install React.js

12. Install Create-React-App using npm (Node Package Manager):

`sudo npm install -g create-react-app`

13. Create new React Project and named it “final” (you can choose the name for your project):

`sudo npx create-react-app final`


### Express.js

14. We will go into the final directory:

`cd final`

15. Create a folder called backend:
	
`sudo mkdir backend`

16. We need go to backend directory:

`cd backend`

17. Use npm init command to create a pack .json file:

`sudo npm init -y`

18. Install Express in the final directory and save it in the dependencies list:

`sudo npm install express --save`


	We’re done! Now we can move on to the Web App Tutorial.





         
