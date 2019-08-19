## CONTAINER MARIABD
### Sem senha
$ docker run --name mariadb-glpi -v /var/opt/mariadb/data:/var/opt/mariadb/data -e MYSQL_ALLOW_EMPTY_PASSWORD=yes -e MYSQL_DATABASE=glpi -p 3306:3306 -d mariadb

### Com senha
$ docker run --name mariadb-glpi -v /var/opt/mariadb/data:/var/opt/mariadb/data -e MYSQL_ROOT_PASSWORD=Senh@Maria -e MYSQL_DATABASE=glpi -p 3306:3306 -d mariadb

### Comandos no MariaDB
mysql -u root -p;

show databases;

use bd_xyz;

show tables;

### Restaura banco GLPI sem senha

Obs.: pode ser necessário criar o banco antes (create database 'bd_abc')

$ docker exec -it idcontainer /bin/bash

$ mysql < /var/opt/mariadb/data/dump_banco.sql
### Restaura banco GLPI com senha
$ mysql -p < /var/opt/mariadb/data/dump_banco.sql

### Cria usuário se instanciou sem senha
CREATE USER 'usr_glpi'@'%' IDENTIFIED BY 'Senh@Maria';
GRANT ALL PRIVILEGES ON * . * TO 'usr_glpi';