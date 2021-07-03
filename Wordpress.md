Para criar esse container foi utilizado a seguinte ação.

### | Configuração do Wordpress no Docker-Compose

##### Caminho: [/docker-compose.yml](https://github.com/gabrielf7/docker-compose-wordpress-php/blob/master/docker-compose.yml)

```
version: "3.7"
services: 
  wordpress:
    image: wordpress
    container_name: wordpress-container
    environment:
      WORDPRESS_DB_HOST: db
      WORDPRESS_DB_USER: devjg
      WORDPRESS_DB_PASSWORD: devjg
      WORDPRESS_DB_NAME: devjg
    volumes:
      - ./www/wp:/var/www/html
      - ./www:/var/www/html/wp-content/plugins/meu-plugin
    restart: always

```
|_>  Esse arquivo define algumas configurações básicas que será utilizada quando o container estiver levantado.

### | Run para o comando Docker-Compose

##### Caminho: [/](https://github.com/gabrielf7/docker-compose-wordpress-php)

```

docker-compose up -d

```
|_> Com esse comando utilizado no terminal da pasta raiz, será possível criar e levantar o container. Observe mais comandos [nesse link](https://github.com/gabrielf7/docker-compose-wordpress-php/wiki/Comandos-Importantes).

### | Configuração do Worpress já setado

##### Caminho: [/www/wp/wp-config.php](https://github.com/gabrielf7/docker-compose-wordpress-php)

![](https://github.com/gabrielf7/docker-compose-wordpress-php/blob/master/www/setWordpress-config-correta.png)

|_> Caso ocorra erros nesse recurso depois de levantar os containers, insira os dados conforme a imagem e caminho do arquivo.







