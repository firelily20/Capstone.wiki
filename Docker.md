## Description 
Because we were lacking resources at our respective homes and we ran out of time to set it up and test it properly, below is a write up for how ChampOS can be put onto Docker. Docker has some great walkthroughs on their website so we will be linking relevant ones as well. 

## Registration to Docker
To sign up with Docker hub and make it to where the ChampOS docker image could easily be worked on and passed around, first an account needs to be created, then the organization needs to be created, and lastly, the team members need to be added. Below are two links to walkthrough this. 

To create the accounts: https://docs.docker.com/docker-id/ \
To create the organization and add team members: https://docs.docker.com/docker-hub/orgs/ 

## Docker Compose file
Writing the docker compose file to set up the OS and help set up the containers can be difficult. Below are some links that could help with the writing of the file. 

Writing the docker compose file: \
https://docs.docker.com/compose/ \
https://docs.docker.com/compose/gettingstarted/ 

Setting up the OS as a Docker Compose File: \
https://docs.docker.com/compose/environment-variables/


## Convert the ISO to a Docker image
If you want to create a docker image, take the ISO and follow the guide below. Note: the walkthrough uses Ubuntu though it can be used on any linux distro.  

Walkthrough: https://www.techrepublic.com/article/how-to-convert-an-iso-to-a-docker-image/ 

## Networking with Docker Containers
Depending on the server the containers are going to be on, networking can be tricky. below are three links that will help set it up. 

Overview: https://docs.docker.com/network/ \
Bridging to containers: https://docs.docker.com/engine/tutorials/networkingcontainers/ \
docker network command: https://docs.docker.com/engine/reference/commandline/network/

