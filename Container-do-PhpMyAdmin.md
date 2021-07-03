Para criar esse container foi divido em três ações.

### | Configuração do PhpMyAdmin no Docker-Compose

##### Caminho: [/docker-compose.yml](https://github.com/gabrielf7/docker-compose-wordpress-php/blob/master/docker-compose.yml)

```
version: "3.7"
services: 
  phpmyadmin:
    image: phpmyadmin/phpmyadmin
    container_name: phpmyadmin-container
    environment:
      MYSQL_DATABASE: devjg
      MYSQL_USER: devjg
      MYSQL_PASSWORD: devjg
      MYSQL_ROOT_PASSWORD: devjg
    ports:
      - "8080:80"
    volumes:
      - ./server/uploads.ini:/usr/local/etc/php/conf.d/php-phpmyadmin.ini
    restart: always
    depends_on: 
      - db

```
|_>  Esse arquivo define algumas configurações básicas que será utilizada quando o container estiver levantado.

### | Configuração do Arquivo Upload.ini

##### Caminho: [/server/uploads.ini](https://github.com/gabrielf7/docker-compose-wordpress-php/blob/master/server/uploads.ini)

```
 file_uploads = On
 memory_limit = 700M
 upload_max_filesize = 700M
 post_max_size = 700M
 max_execution_time = 700
 max_file_uploads = 70000
 max_execution_time = 7000
 max_input_time = 7000

```
|_>  Esse arquivo define configurações de upload para o PhpMyAdmin.


### | Run para o comando Docker-Compose

##### Caminho: [/](https://github.com/gabrielf7/docker-compose-wordpress-php)

```

docker-compose up -d

```
|_> Com esse comando utilizado no terminal da pasta raiz, será possível criar e levantar o container. Observe mais comandos [nesse link](https://github.com/gabrielf7/docker-compose-wordpress-php/wiki/Comandos-Importantes).