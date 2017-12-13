## CONTAINER GLPI
- Sobe o novo container e o liga ao container mariadb-glpi criado anteriormente ([veja aqui](https://github.com/danielsbezerra/Docker/wiki/MariaDB)).

$ docker run --name glpi --link mariadb-glpi:mariadb -p 80:80 -d diouxx/glpi

