# Welcome to the Docker wiki!


## Registry
A service responsible for hosting and distributing images. The default registry is the Docker Hub, Google Container Registry, AWS Container Registry etc.

## Repository
A collection of related images, usually providing different versions of the same application or service.

## Tag
An alphanumeric identifier attached to images within a repository (e.g., 14.04 or stable ).

## Iniciar o Docker deamon server
$ service docker status

$ service docker start

## Adicionar usuário ao grupo docker
- não precisar de sudo em todo comando

sudo usermod -aG docker $USER

### Apagar imagens intermediárias

Quando do build ou download de imagens do Docker Hub, o Docker cria imagens intermediárias (tag <.none.>), por isso, após este processo, é interessante que seja executado o seguinte comando para limpar estas imagens:

docker image prune -f


## Runtime directory and storage driver
You may want to control the disk space used for Docker images, containers, and volumes by moving it to a separate partition. To accomplish this, set the following flags in the daemon.json (/etc/docker) file:

{
    "data-root": "/mnt/docker-data",
    "storage-driver": "overlay"
}
