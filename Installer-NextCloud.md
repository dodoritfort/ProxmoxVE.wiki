> pkg_add -i nano wget bzip2 certbot

> pkg_add -i php-5.6.30

> rcctl enable php56_fpm

> rcctl start php56_fpm

> cp /etc/examples/httpd.conf /etc/httpd.conf

> nano /etc/httpd.conf

```
# $OpenBSD: httpd.conf,v 1.16 2016/09/17 20:05:59 tj Exp $

server "cloud.votredomaine.fr" {
        listen on * port 80
        root "/htdocs/nextcloud/"
        directory index index.php

        # Set max upload size to 3Gb (in bytes)
        connection max request body 537919488

        # First deny access to the specified files
        location "/db_structure.xml" { block }
        location "/.ht*"             { block }
        location "/README"           { block }
        location "/data*"            { block }
        location "/config*"          { block }

        location "/*.php*" {
                fastcgi socket "/run/php-fpm.sock"
        }
}

# Include MIME types instead of the built-in ones
types {
        include "/usr/share/misc/mime.types"
}
```

> httpd -n

> rcctl enable httpd

> rcctl start httpd

> cd /var/www/htdocs

> wget https://download.nextcloud.com/server/releases/nextcloud-11.0.2.tar.bz2

> tar xfvj nextcloud-11.0.2.tar.bz2

> rm nextcloud-11.0.2.tar.bz2

> chown -R www:daemon /var/www/htdocs/nextcloud

> pkg_add -i pkg_add -i php-zip-5.6.30 php-gd-5.6.30 php-curl-5.6.30 php-intl-5.6.30 php-bz2-5.6.30 pecl-redis icu4c php-mysqli-5.6.30

> cp /etc/php-5.6.sample/* /etc/php-5.6/

> nano /etc/php-5.6.ini

```
post_max_size = 5000M
upload_max_filesize = 5000M
```

> rcctl restart php56_fpm

> pkg_add -i mariadb-server php-pdo_mysql-5.6.30 php-mysql-5.6.30

> /usr/local/bin/mysql_install_db

> nano /etc/login.conf

Et ajouter à la fin du fichier.

```
mysqld:\
	:openfiles-cur=1024:\
	:openfiles-max=2048:\
	:tc=daemon:
```

> [ -f /etc/login.conf.db ] && cap_mkdb /etc/login.conf

> rcctl enable mysqld && rcctl start mysqld

> /usr/local/bin/mysql_secure_installation

PS : Le mot de passe par défaut est `vide`. Donc il suffit de valider en appuyant sur la touche Entrée lorsque le script demandera le mot de passe root actuel.

> install -d -m 0711 -o _mysql -g _mysql /var/www/var/run/mysql

> nano /etc/my.cnf

```
[client]
	socket = /var/www/var/run/mysql/mysql.sock

[mysqld]
	socket = /var/www/var/run/mysql/mysql.sock
```

> rcctl restart mysqld

> mysql -u root -p

> CREATE DATABASE nextcloud;

> CREATE USER 'nextcloud'@'localhost' IDENTIFIED BY 'votremotdepasse';

> GRANT ALL PRIVILEGES ON nextcloud.* TO 'nextcloud'@'localhost';