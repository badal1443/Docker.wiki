# Welcome to the Docker wiki created by Badal.

Recording all important commands and, use cases and fixes as I go along.

## Basic Commands

Command | Description
------------ | -------------
docker --version | Checks the version of docker installed on the system (node).
docker image ls | lists all images present locally on the system.
docker container ls -a | lists all containers. Visit this url for more details. https://docs.docker.com/engine/reference/commandline/container_ls/
docker image push <dockerhubid>/<repo>:<imageName> | Pushes the created image on dockerhub.
docker image rm <dockerhubid>/<repo>:<imageName> | Delete an image on the system.
docker container stop container_name | Stops a running container.
docker container rm container_name | removes a stopped container.
docker container start containe_name| starts a stopped container.
docker container rm -f containe_name/ID| remove a running container.
Ctrl + P + Q | To come out of a container without terminating it.

After installing docker desktop on the system, run the command


### Build a docker image for a codebase using Dockerfile.
**Navigate to the directory containing Dockerfile and use the following command to build an image.

**Command:** 
`docker image build -t <dockerhubid/dockerhubrepo>:<imageName> <dirNameWhereDockerFileexists>`

**Example: **
`docker image build -t badalexample/test imageName .`

where the dot represents the current directory where this command is run.

### Upload the built image to docker hub. (For this you'll need to sign up and sign in to the docker hub using docker desktop).

Use this command to upload a created docker images on Dockerhub or any other repository like artifactory.

**Example:** 
`docker image push <dockerhubid>/<repo>:<imageName>`

**Download and run an image as a container.**
`docker container run -d --name <givenName> -p 8000:8080 <dockerhubid>/<repo>:<imageName>`
Use the URL HTTP://localhost8080

**Stop running container.**
docker container stop container_name
SIGTERM signal is sent to the container to gracefully terminate it, if it's not done in 10 mins, it will send SIGKILL signal.

list the running container

**Start a container**
`docker container start container_name or container_id`

**Delete a container**
`docker container rm conatiner_name or container_id`


----------------

Running a container attached to the terminal.

For example, running a shell as the main application in alpine Linux as a container attached to the terminal on mac.

`docker container run -it ubuntu bash`

*Note: If you want to exit out from a running container without terminating it (e.g. exit command will terminate container). Use Ctrl + P + Q command, and you will come to the terminal window without stopping or terminating the running container*

