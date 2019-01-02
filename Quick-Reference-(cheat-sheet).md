# Get started
https://docs.docker.com/get-started/
## Config
### Start and create a container
service docker start
docker run hello-world
### Configure not to need sudo
sudo usermod -aG docker $USER
## Commands
### Search images (hub and local)
docker search [image name]
### Download image
docker pull [image]
### Create container (background -d)
docker run -d [image name]
### Create and interact (terminal)
docker run -it [container] /bin/bash
Eg.: docker run -it ubuntu /bin/bash
### Create and give a name
docker run --name [container name] [image name]
Eg.: docker run --name ubuntu_daniel ubuntu
### List
docker container ls ou docker ps
### Stop
docker stop [container]
### Restart
docker start [container]
### Copy files from a container
docker cp [container]:[container path] [host path]
### Copy files to a container
docker cp [host path] [container]:[container path]
### Execute a command
docker exec -it [container] [command]
Eg.: docker exec -it ubuntu ifconfig eth0
### Attach to the container stdout
docker container attach [container]
### Port mapping
docker run -it -p [host port]:[container port] [container id]
Eg.: docker run -it -p 8080:80 nginx
### Remove containers by status
docker container rm $(docker container ls -aq -f "status=exited")
### Show used resources
docker stats [container]
### Show details
docker inspect [container]
### List images
docker image ls ou docker images
### Delete images
docker image -rm [image id] ou docker rmi -f [image id]
### Delete many imagens
docker image rm $(docker image ls -q)
### Cria uma nova imagem com as mudanças do contêiner
docker container commit [container] [REPOSITORY[:TAG]]
Eg.: docker commit 3b64e4b39127 imagemnginx:1.0
### Cria uma nova imagem com as mudanças do contêiner
docker built -t [image:tag] [path]
Eg.: docker build -t imagemnginx:1.0 .