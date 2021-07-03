Para criar esse container foi divido em três ações.

### | Configuração do Apache e PHP no Docker-Compose

##### Caminho: [/docker-compose.yml](https://github.com/gabrielf7/docker-compose-wordpress-php/blob/master/docker-compose.yml)

```
version: "3.7"
services: 
  web:
    image: webdevops/php-apache:alpine-php7
    container_name: php-container
    restart: always
    volumes:
      - ./www:/var/www/html
      - ./www:/app
    ports:
      - "8888:80"
    depends_on: 
      - wordpress
    links:
      - db

```
|_>  Esse arquivo define algumas configurações básicas que será utilizada quando o container estiver levantado.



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