# mysql
docker run --name mysql -d -p 3306:3306 -v  D:\data\mysql\conf.d:/etc/mysql/conf.d -v D:\data\mysql\logs:/logs -v D:\data\mysql\data:/var/lib/mysql -e MYSQL_ROOT_PASSWORD=123456 mysql

# php-fpm
docker run --name php-fpm -p 9000:9000 -v /Users/chenyun/Project/data/www:/www -d bitnami/php-fpm

# nginx
docker run --name nginx -p 8080:80 -v /Users/chenyun/Project/data/nginx/conf.d:/etc/nginx/conf.d -v /Users/chenyun/Project/data/www:/www --link php-fpm:php -d nginx

# phpmyadmin
docker run --name phpmyadmin -d -p 8081:80 -e PMA_ARBITRARY=1 phpmyadmin/phpmyadmin

# docker镜像私服 registry
docker run -d -p 5000:5000 --restart=always --name registry -v D:\data\registry:/var/lib/registry registry