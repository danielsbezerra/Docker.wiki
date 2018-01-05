# Welcome to the Docker wiki!
## Dicas Linux
### Distribuição e versão

Editar o ~./bashrc para adicionar aliases

alias ls="ls -lhap --block-size=M"

alias cls="clear"


### Distribuição e versão

$ cat /etc/os-release
### Apagar imagens intermediárias

Quando do build ou download de imagens do Docker Hub, o Docker cria imagens intermediárias (tag <none>), por isso, após este processo, é interessante que seja executado o seguinte comando para limpar estas imagens:

docker image prune -f