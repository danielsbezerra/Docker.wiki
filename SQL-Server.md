## Linux SQL Server 2017
### Original
docker run -e 'ACCEPT_EULA=Y' -e 'SA_PASSWORD=Senha012' -p 1400:1433 -v sqlvolume:/var/opt/mssql -d  microsoft/mssql-server-linux:2017-latest
Ex.: docker container rename [container] sqldw

### Personalizado
docker run --name mssql-replica -v /var/opt/mssql/data:/var/opt/mssql/data -e 'ACCEPT_EULA=Y' -e 'SA_PASSWORD=Senh@Mssql' -p 1433:1433 -d microsoft/mssql-server-linux:latest

### Arquivos de dados em outro host que não o Docker Host
- requer previamente no host: sudo mount.cifs //gtidbezerra/e$ ./gtidbezerra-drv-e -o user=dbezerra)

docker run --name mssql-replica2 -v /home/dbezerra/gtidbezerra-drv-e/Bancos:/var/opt/mssql/data -e 'ACCEPT_EULA=Y' -e 'SA_PASSWORD=Senh@Mssql' -p 1433:1433 -d microsoft/mssql-server-linux:latest