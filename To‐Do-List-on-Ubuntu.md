# Basic To-Do List
Welcome to the Basic-To-Do-List wiki!

# NOTE: ALL CODE WILL BE PROVIDED IN THE CODE SECTION OF THIS GITHUB. The code section shows the code already in the todo-app folder!

## Download Docker and docker-compose and other necessities
The below commands will install docker and docker-compose. <br>
`sudo apt install docker.io -y` <br>
`sudo systemctl enable docker --now` <br>
`docker --version` <br>
`sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose` <br>
<br>
Download Python: <br>
`sudo apt install python3 python3-pip` <br>
<br>
Install a code editor (Recommended): <br>
`sudo snap install --classic code`

## To-Do List
Create a Project directory and organize it as follows:
- todo-app/
- │── backend/
- │   ├── app.py
- │   ├── requirements.txt
- │   ├── Dockerfile
- │── frontend/
- │   ├── index.html
- │   ├── styles.css
- │   ├── script.js
- │   ├── Dockerfile
- │── db/
- │   ├── init.sql
- │── docker-compose.yml

# Code for the files
Go through and add the code to all of the files.

## backend

### app.py
Go to <>Code and app.py code is in backend

### requirements.txt
Go to <>Code and requirements.txt code is in backend

### Dockerfile
Go to <>Code and Dockerfile code is in backend

## frontend

### index.html
Go to <>Code and index.html code is in frontend

### styles.css
Go to <>Code and styles.css code is in frontend

### script.js
Go to <>Code and script.js code is in frontend <br>
MAKE SURE TO CHANGE THE URL IN `await fetch('http://docker01-alex:5000/tasks');` TO YOUR HOSTNAME OR IP ADDRESS. THERE ARE TWO URLS YOU HAVE TO CHANGE.

### Dockerfile
Go to <>Code and Dockerfile code is in frontend

## db

### init.sql
Go to <>Code and init.sql code is in db

## docker-compose.yml
Go to <>Code and docker-compose.yml code is on the main page

## Running the site
Once done adding all the code to the files. run `docker-compose up --build` to start docker. <br>
You should now be able to navigate to http://<hostname or IP>:80 <br>

### That's it! You now have a basic to-do list where you can add or delete items for a list! You can also use this for tasks!