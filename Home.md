# Welcome to the Docker wiki!
## Dicas Linux
### Editar o ~/.bashrc para adicionar aliases

alias ls="ls -lhap --block-size=M"

alias cls="clear"

### Arquivos de dados em outro host que não o Docker Host
- requer previamente no host: sudo mount.cifs //gtidbezerra/e$ ./gtidbezerra-drv-e -o user=dbezerra)

### Distribuição e versão

$ cat /etc/os-release


## Iniciar o Docker deamon server
$ service docker status

$ service docker start

## Adicionar usuário ao grupo docker
- não precisar de sudo em todo comando

sudo usermod -aG docker $USER

### Apagar imagens intermediárias

Quando do build ou download de imagens do Docker Hub, o Docker cria imagens intermediárias (tag <.none.>), por isso, após este processo, é interessante que seja executado o seguinte comando para limpar estas imagens:

docker image prune -f