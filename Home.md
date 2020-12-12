# Welcome to the Docker wiki created by Badal.

Recording all important commands and, use cases and fixes as I go along.

## Basic Commands

After installing docker desktop on the system, run the command

docker --version

to check the version of docker installed on your system.

Run docker images to see the images present in docker in your system.

docker images.

### Create image 

**command:** `docker image build -t <dockerhubreponame/repo>:<imageName> <dirNameWhereDockerFileexists>`

example: `docker image build -t badalexample/test imageName .`

where dot represents the current directory where this command is run

Upload image to docker hub

Download and run image as container on local system

Test the Containerized app.


Stop a container

list the running container

Start a container

Delete a container

