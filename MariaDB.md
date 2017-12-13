## CONTAINER MARIABD
### Sem senha
$ docker run --name mariadb-glpi -v /var/opt/mariadb/data:/var/opt/mariadb/data -e MYSQL_ALLOW_EMPTY_PASSWORD=yes -e MYSQL_DATABASE=glpi -p 3306:3306 -d mariadb

### Com senha
$ docker run --name mariadb-glpi -v /var/opt/mariadb/data:/var/opt/mariadb/data -e MYSQL_ROOT_PASSWORD=Senh@Maria -e MYSQL_DATABASE=glpi -p 3306:3306 -d mariadb

### Comandos no MariaDB
mysql -u usr_glpi;
mysql -u root -p;
show databases;
use glpi;
show tables;

### Restaura banco GLPI sem senha
$ docker exec -it idcontainer /bin/bash
$ mysql glpi < /var/opt/mariadb/data/banco_glpi.sql (pode ser necessário criar o schema 'glpi' antes
### Restaura banco GLPI com senha
$ mysql -p glpi < /var/opt/mariadb/data/banco_glpi.sql

### Cria usuário se instanciou sem senha
CREATE USER 'usr_glpi'@'%' IDENTIFIED BY 'Senh@Maria';
GRANT ALL PRIVILEGES ON * . * TO 'usr_glpi';