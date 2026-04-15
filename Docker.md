
## How to run the docker image for ocssw and seadas-ocssw server jar file?

1. Install Docker Desktop (https://www.docker.com/products/docker-desktop/). 

2. Please make sure that you have created a valid [.netrc file](https://oceancolor.gsfc.nasa.gov/data/download_methods/?tab=download-methods-tab#netrc) in your home directory ($HOME).

3. Under your `$HOME` directory, create the `"ocssw"` and `"seadasClientServerShared"` directories if they don't already exist. (NOTE: You can create these directories anywhere that you have full permission to operate. You have to provide the full path later)

For example,

`> cd `

`> mkdir ocssw`

`> mkdir seadasClientServerShared`

4.  Make sure Docker Desktop is running before running the following command in Windows Power Shell's command line:

` docker run -v $HOME/ocssw:/root/ocssw -v $HOME/seadasClientServerShared:/root/seadasClientServerShared -v $HOME/.netrc:/root/.netrc -p 6400:6400 -p 6402:6402 -p 6403:6403 -t seadas/ocssw-run:1.2 `

#

## How to get into a Docker Container?

### If the container has already exited (maybe due to some error), you can do

$ docker run --rm -it --entrypoint /bin/ash image_name
or

$ docker run --rm -it --entrypoint /bin/sh image_name
or

$ docker run --rm -it --entrypoint /bin/bash image_name

### To bash into a running container, type this:

docker exec -it container_name /bin/bash
or

docker exec -it container_name sh

### [How can I delete all local Docker images?](https://stackoverflow.com/questions/44785585/how-can-i-delete-all-local-docker-images)

Unix


To delete all containers including its volumes use,

docker rm -vf $(docker ps -aq)
To delete all the images,

docker rmi -f $(docker images -aq)

Remember, you should remove all the containers before removing all the images from which those containers were created.

Windows - Powershell

docker images -a -q | % { docker image rm $_ -f }
Windows - Command Line

for /F %i in ('docker images -a -q') do docker rmi -f %i


## How to build docker image from a Dockerfile

## How to run docker image in Linux from command line

1. `docker login` (login with your username and password on DockerHub)

2. `docker run -v $HOME/ocssw:/root/ocssw -v $HOME/seadasClientServerShared:/root/seadasClientServerShared -p 6400:6400 -p 6402:6402 -p 6403:6403 -t seadas/ocssw-run:1.1`

NOTE: After an upgrade, you may get permission denied message. In that case, execute the following command:

`sudo chmod 666 /var/run/docker.sock`

