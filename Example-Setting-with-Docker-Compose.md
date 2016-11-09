
```yml
version: '2'
services:
  web:
    image: hivelocityinc/mantle
    ports:
      - "80:80"
      - "443:443"
      - "3306:3306"
    volumes:
      # Application source
      - $PWD/src:/var/www/html/your-app
      # Initial DB data
      - $PWD/databases:/initdb.d/schema
      - $PWD/databases:/initdb.d/schema
      # after run script
      - $PWD/after_run.sh:/after_run/after_run.sh
    environment:
      NGINX_SERVER_NAME: your-app.dev
      NGINX_DOCUMENT_ROOT: /var/www/html/your-app
      MYSQL_ROOT_PASSWORD: abcdef123456
      MYSQL_DATABASE: yourappdb
      MYSQL_USER: yourappdb
      MYSQL_PASSWORD: yourappdb
```