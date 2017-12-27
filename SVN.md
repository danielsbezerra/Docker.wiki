docker run --name svn-server-hook --detach --volume /home/svn:/var/opt/svn --publish 3690:3690 garethflowers/svn-server

Cria repositório: 
docker exec -it svn-server-hook svnadmin create new-repo

Instala o bash e o nano
$ apk update
$ apk upgrade
$ apk add bash
$ apk add nano