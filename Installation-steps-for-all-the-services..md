Welcome to the devengers wiki!


## Environment setup for  DataRetrieval, DataModelling and DataAnalysis service.

--- location ---

After git pull you will find three folders with the same name as of the services mentioned above. 

--- Install docker ---
1) Mac OS - https://docs.docker.com/docker-for-mac/install/
2) Windows - https://docs.docker.com/docker-for-windows/install/
3) Ubuntu - https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-18-04



---- rabbitmq setup -------
1) pull rabbimq image:
   docker pull rabbitmq:3-management

2) run the image in a container (rabbitmq-server):
   docker run -d -p 15672:15672 -p 5672:5672 --name rabbitmq-server rabbitmq:3-management

---- postgres setup----
1) docker run -d -p 5432:5432 --name postgres postgres
2) docker exec -it postgres bash
3) psql -U postgres
4) CREATE DATABASE dataretrieval_db
5) CREATE DATABASE dataresult_db
6) CREATE DATABASE datamodelling_db
7) exit from Postgres (\q) and then from bash (exit).

------ python services -------
1) install python virtual environment in your system.
   follow this link.
   https://raturi.in/blog/installing-python-virtual-environment-ubuntu-mac-and-windows/

2) Open 3 terminals in command prompt

3) start the python virtual environment in all three terminals.
in any one terminal type the following commands to install dependencies.
(Flask, nexradaws, psycopg2 , pika)
pip install pika
pip install Flask 
pip install psycopg2-binary
pip install nexradaws

4) now start one service per terminal.

   python3 dataretrieval.py run

   python3 datamodelling.py run

   python3 dataanalysis.py run

