## Linux SQL Server 2017
### Original
docker run -e 'ACCEPT_EULA=Y' -e 'SA_PASSWORD=Senha012' -p 1400:1433 -v sqlvolume:/var/opt/mssql -d  microsoft/mssql-server-linux:2017-latest
Ex.: docker container rename [container] sqldw

### Personalizado
$ docker volume create MSSQL-DB-Volume

$ docker run --name mssql-replica --mount type=volume,source=MSSQL-DB-Volume,destination=/var/opt/mssql/data -e 'ACCEPT_EULA=Y' -e 'SA_PASSWORD=Senh@Mssql' -p 1433:1433 -d microsoft/mssql-server-linux:latest