Para criar esse container foi divido em três ações.

### | Criar um arquivo DockerFile

##### Caminho: [/server/db/Dockerfile](https://github.com/gabrielf7/docker-compose-wordpress-php/blob/master/server/db/Dockerfile)

```
FROM mysql
ENV MYSQL_ROOT_PASSWORD devjg

```
|_> Esse arquivo mostra a configuração que serviu na busca pela imagem do container, e também para definir a senha do root para o banco de dados.

### | Configuração do MySQL no Docker-Compose

##### Caminho: [/docker-compose.yml](https://github.com/gabrielf7/docker-compose-wordpress-php/blob/master/docker-compose.yml)

```
version: "3.7"
services: 
  db:
    image: mysql:8.0
    container_name: mysql-container
    command: --default-authentication-plugin=mysql_native_password
    environment:
      MYSQL_DATABASE: devjg
      MYSQL_USER: devjg
      MYSQL_PASSWORD: devjg
      MYSQL_ROOT_PASSWORD: devjg
    volumes:
      - ./server/db/data:/var/lib/mysql
    restart: always

```
|_> Esse arquivo define algumas configurações básicas que será utilizada quando o container estiver levantado.

### | Run para o comando Docker-Compose

##### Caminho: [/](https://github.com/gabrielf7/docker-compose-wordpress-php)

```

docker-compose up -d

```
|_> Com esse comando utilizado no terminal da pasta raiz, será possível criar e levantar o container. Observe mais comandos [nesse link](https://github.com/gabrielf7/docker-compose-wordpress-php/wiki/Comandos-Importantes).


```

docker exec -i mysql-container mysql -uroot -pdevjg < server/db/dados.sql

```
|_> O comando insere as configurações vinda do arquivo “dados.sql” do caminho “server/db/dados.sql”.

