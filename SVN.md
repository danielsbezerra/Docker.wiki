https://store.docker.com/community/images/elleflorio/svn-server

docker run -d --name svn-server -v <hostpath>:/home/svn -p 80:80 -p 3960:3960 elleflorio/svn-server

docker exec -t svn-server htpasswd -b /etc/subversion/passwd <username> <password>

Cria repositório: 
docker exec -it svn-server svnadmin create hook-test-repo

Instala o bash e o nano
$ apk update
$ apk upgrade
$ apk add bash
$ apk add nano