$ docker run -it --name teamcity-server-instance -v /data/teamcity_server/datadir:/data/teamcity_server/datadir -v /opt/teamcity/logs:/opt/teamcity/logs -p 8111:8111 jetbrains/teamcity-server /bin/bash

Token para login com super user é usuário em branco e senha "4469276052643803532".