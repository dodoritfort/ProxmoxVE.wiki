> pkg_add -i nano wget bzip2 certbot

> pkg_add -i php-5.6.30

> rcctl enable php56_fpm

> rcctl start php56_fpm

> cp /etc/examples/httpd.conf /etc/httpd.conf

> nano /etc/httpd.conf

```
# $OpenBSD: httpd.conf,v 1.14 2015/02/04 08:39:35 florian Exp $

#
# Macros
#
ext_addr="*"

#
# Global Options
#
# prefork 3

#
# Servers
#

server "cloud.votredomaine.fr" {
        listen on $ext_addr port 80
        root "/htdocs/cloud/"
        directory index index.php

        location "/*.php*" {
                fastcgi socket "/run/php-fpm.sock"
        }
}

# Include MIME types instead of the built-in ones
types {
        include "/usr/share/misc/mime.types"
}
#
```

> httpd -n

> rcctl enable httpd

> rcctl start httpd

> cd /var/www/htdocs

> wget https://download.nextcloud.com/server/releases/nextcloud-11.0.2.tar.bz2

> tar xfvj nextcloud-11.0.2.tar.bz2

> rm nextcloud-11.0.2.tar.bz2

> chown -R www:daemon /var/www/htdocs/nextcloud

> pkg_add -i pkg_add -i php-zip-5.6.30 php-gd-5.6.30 php-curl-5.6.30 php-intl-5.6.30 php-bz2-5.6.30 pecl-redis icu4c

> cp /etc/php-5.6.sample/* /etc/php-5.6/

> nano /etc/php-5.6.ini

```
post_max_size = 5000M
upload_max_filesize = 5000M
```

> rcctl restart php56_fpm

