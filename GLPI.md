## CONTAINER GLPI
--Sobe o novo container e o liga ao container mariadb-glpi criado anteriormente
$ docker run --name glpi --link mariadb-glpi:mariadb -p 80:80 -d diouxx/glpi

