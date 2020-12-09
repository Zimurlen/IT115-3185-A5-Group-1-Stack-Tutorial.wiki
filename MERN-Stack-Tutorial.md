# How to build a MERN Stack on Ubuntu 18.04 LTS

## Intro:
A MERN stack is a combination of four technologies: 
Mongo DB, Express JS, React JS, and Node JS
This is one of the most relevant stacks in the world and is growing fast in popularity every day, acquiring many developers around the globe in a huge community. The main thing with a MERN stack is that you will be working with JavaScript.
### Front End
React JS: A JavaScript front-end library for building user interfaces. Maintained by Facebook.
Server Tier
Express JS: A structured base designed to develop web applications and APIs.
Node JS: A JavaScript runtime environment built on Chrome’s V8 JS engine.
Database Tier
Mongo DB : A document-based, open-source NoSQL database that provides scalability and flexibility.
There is another stack very similar to MERN called MEAN, which is almost the same but uses Angular instead of React. 

`sudo apt update && sudo apt upgrade -y && sudo apt autoremove -y && wget -qO - https://www.mongodb.org/static/pgp/server-4.2.asc | sudo apt-key add - && echo "deb [ arch=amd64,arm64 ] https://repo.mongodb.org/apt/ubuntu bionic/mongodb-org/4.2 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-4.2.list && sudo apt update && sudo apt install mongodb-org -y && sudo curl -sL https://deb.nodesource.com/setup_12.x | sudo -E bash - && sudo apt install nodejs -y`