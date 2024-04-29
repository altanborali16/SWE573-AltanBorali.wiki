# MVP Report

## Git Repo Information

You can download git repo from [gitrepo](https://github.com/altanborali16/SWE573-AltanBorali). For the MVP you can use MVP branch.

From the README file on [gitrepo](https://github.com/altanborali16/SWE573-AltanBorali) you can build your backend and frontend.

Yet here is also the readme file instructions:

###  Back-end

projectrepo/community_back_end run => pip install requirements.txt

Database created for postgresql if you do not have it you can download from => https://www.postgresql.org/
With that you can also use pgAdmin.

projectrepo/community_back_end/community_back_end/settings.py =>Refill datbase information
![image](https://github.com/altanborali16/SWE573-AltanBorali/assets/93518063/a75000e6-04dc-48ad-a5db-d653f266bdb3)

projectrepo/community_back_end :

run python manage.py makemigrations

run python manage.py migrate

After that step your database tables should be created.


###  Front-end
If you dont have node.js first download node.j from https://nodejs.org/en/download/current

projectrepo/communit_front_end :

run npm i (only once)

run npm start (on every start)

### Database
For the database here are the excel files for tables.

[auth_user.csv](https://github.com/altanborali16/SWE573-AltanBorali/files/15147537/auth_user.csv)

[authtoken_token.csv](https://github.com/altanborali16/SWE573-AltanBorali/files/15146939/authtoken_token.csv)

[backend_community.csv](https://github.com/altanborali16/SWE573-AltanBorali/files/15146948/backend_community.csv)

[backend_post.csv](https://github.com/altanborali16/SWE573-AltanBorali/files/15146962/backend_post.csv)

[backend_posttemplate.csv](https://github.com/altanborali16/SWE573-AltanBorali/files/15146973/backend_posttemplate.csv)

### Run

After adding information to the tables and running backend and frontend. For login :

username : Uskudarli

Password : 1234 


## Project Overview

### Infrastructure 

* Backend : Django
* Frontend : React
* Database : PostgreSQL
* Code IDE : VS Code
* Database IDE : PgAdmin

Choices for the infrastructure is that first of all they are free and I have a little bit knowledge on react, VS Code and PostgreSQL. For django I do not have any experience so for the learning achievement it is a nice challenge for me to learn django and also to improve my skills on python.

### Implementation

**Closed Topics :**
* Database tables with relations created
* Register
* Login
* Create community with default template
* Create template
* Create post from template

**Open Topics :**
* Search functionality
* Follow community
* Add managers to community
* User roles on community (creating template only for owner and managers)

To give a brief information about project, user can register, login and then view his/her communities, can create new community, create template and create post in the community. As search and following communities are not implemented one user cannot display other users community. To more simple way communities are only for owner. 