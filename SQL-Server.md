## Linux SQL Server 2017
docker run -e 'ACCEPT_EULA=Y' -e 'SA_PASSWORD=Senha012' -p 1400:1433 -v sqlvolume:/var/opt/mssql -d  microsoft/mssql-server-linux:2017-latest
docker container rename [container] sqldw