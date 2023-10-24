Intro: 
Docker is similar to the mini anaconda environments we use in machine learning. The difference between them is that Anaconda is for managing packages for Python projects. In contrast, docker is a tool for packaging everything needed to run an application: the code, libraries, and tools. Docker is a container for the project that makes it easy so that we all have the same coding environment in this case we are using it to help us interact with the database.

pgAdmin is an open source tool for administration and management for postgresql. Its a gui for postgres essentially. 

PostgreSQL is a open source relational database basically another thing similar to mysql 

INSTALLATION FOR DOCKER:
install the docker desktop - https://www.docker.com/products/docker-desktop/
simply follow the installation instructions there isnt much just continue/accept and then ignore the window about wsl after restart Exit out of the window and run the following in the git bash terminal in vscode to update wsl

```
wsl --update
```
Now run DOCKER DESKTOP APP ON YOUR PC

PASTE THE FOLLOWING in a file called docker-compose.yml I recommend putting it in the parent directory of where you are storing the git stuff 

```
version: "3.8"
services:
  db:
    image: postgres
    container_name: local_pgdb
    restart: always
    ports:
      - "5432:5432"
    environment:
      POSTGRES_USER: user-name
      POSTGRES_PASSWORD: mysecretpassword
    volumes:
      - local_pgdata:/var/lib/postgresql/data
  pgadmin:
    image: dpage/pgadmin4
    container_name: pgadmin4_container
    restart: always
    ports:
      - "8888:80"
    environment:
      PGADMIN_DEFAULT_EMAIL: admin@email.com
      PGADMIN_DEFAULT_PASSWORD: adminpassword
    volumes:
      - pgadmin-data:/var/lib/pgadmin

volumes:
  local_pgdata:
  pgadmin-data:
```

Change the file to have your passwords and emails configured so change the following lines

```
POSTGRES_USER: user-name
POSTGRES_PASSWORD: mysecretpassword
PGADMIN_DEFAULT_EMAIL: admin@email.com
PGADMIN_DEFAULT_PASSWORD: adminpassword
```

Go to the directory where you made the docker-compose.yml

```
docker-compose up -d
```

A windows will pop up asking for access. Please accept and after it the command is finished running what you need to do is connect pgAdmin with postgres 

To access pgAdmin got to http://localhost:8888
LOG IN with password and email you set up in docker-compose.yml file 

PGADMIN_DEFAULT_EMAIL: admin@email.com

PGADMIN_DEFAULT_PASSWORD: adminpassword

Once logged in
- Click on the "Add New Server"  
- In the "General" tab, enter a name for your server (its can be any name its simply for pgadmin to know what server you are referring to within the added servers in our case we should only have one so name it anything).
- Click the "Connection" tab
- Type in HOSTNAME/ADDRESS ```db```
- In port ```5432```
- In username POSTGRES_USER: user-name
- in password POSTGRES_PASSWORD: mysecretpassword
- go to "General" and Click SAVE to add the server 

YOU ARE DONE 
You should now see your PostgreSQL server in the left sidebar under "Servers." You can expand it to access the databases and perform various management tasks.


// need to check how to deal with the backgournd procs do i just leave it running or no 
to shut down the pgadmin and postgres server simply run within directory you have the docker-compose.yml

```
docker-compose down
```

The database server will persist because it is saved within volumes specified directory and to start the server 
run the following command then proceed to login to the pgadmin in http://localhost:8888
```
docker-compose up -d
```

INTERACTING WITH PGADMIN and the postgres
After logging in on the left side is the different databases and to create a database for example, select the option to create 
a database by right clicking on and an option create will appear hover over it and create database will appear click it. Afterwards right click on the database you made and then click on "script", you can then use the most of the sql queries we learned to run click the play button at the top. Also to see the results you will need to pull the bottom window up which is similar to the vs code terminal. 

An example to create a table 

```
create table table_name(); 
```   

To show the table 

```
select * from table_name
```

To drop the table 

```
drop table_name
```

Now to be able to run the pgadmin, and postgres you need to docker desktop needs to be running so you need to boot it up again once you shutdown your pc. 






