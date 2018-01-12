Docker Store
https://store.docker.com/community/images/elleflorio/svn-server

Passo a passo completo em https://medium.com/@elle.florio/the-svn-dockerization-84032e11d88d

docker run -d --name svn-server -v hostpath:/home/svn -p 80:80 -p 3960:3960 elleflorio/svn-server

docker exec -t svn-server htpasswd -b /etc/subversion/passwd dbezerra labgti2017

### Cria repositório

docker exec -it svn-server svnadmin create /home/svn/hook-test-repo

chmod 777 /home/svn/hook-test-repo

### Instala o bash e o nano

$ apk update

$ apk upgrade

$ apk add bash

$ apk add nano