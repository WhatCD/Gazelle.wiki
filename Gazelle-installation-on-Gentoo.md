These coding standards apply to legacy (PHP) Gazelle. For the new project, see https://github.com/meteor-gazelle/.

# Installing Gazelle dependencies #

We're going to first install a few things on our base system:

* git
* nginx
* php
* memcache

## Configuring pre-install flags ##

Make sure you execute the following commands:

    echo "dev-lang/php fpm" >> /etc/portage/package.use
    echo "app-admin/eselect-php fpm" >> /etc/portage/package.use
    echo ">=app-eselect/eselect-php-0.9.1 fpm" >> /etc/portage/package.use
    echo 'PHP_TARGETS="php5-5"' >> /etc/portage/make.conf

## Installing ##

Execute the following command:

    emerge nginx php dev-vcs/git memcached pecl-memcache mysql
    EXTRA_ECONF="--with-mysql" emerge app-misc/sphinx

Time to make some coffee.

## Post-install configuration ##

###Make sure services start on boot: ###

    rc-update add nginx default
    rc-update add php-fpm default
    rc-update add mysql default

### Configure nginx

    nano -w /etc/nginx/nginx.conf

Make sure the `server` section looks like this: 

        server {
                server_name localhost;
 
                access_log /var/log/nginx/localhost.access_log main;
                error_log /var/log/nginx/localhost.error_log info;
 
                root /var/www/localhost/;

                index index.php index.html;
 
                location ~ .php$ {
                        fastcgi_pass 127.0.0.1:9000;
                        include fastcgi.conf;
                }
        }

So remove the `listen 127.0.0.1;` line and add the `location` section and `index` line.

### Configure PHP ### 

    nano -w /etc/php/fpm-php*/php.ini

**Change the following settings:**
1. `short_open_tag = On`

Change the same settings in `/etc/php/cli-php*/php.ini`

### Configuring MySQL ###

Run 

    emerge --config mysql 

Don't forget the root password you set!

# Setting up Gazelle #

## Cloning the Gazelle repository ##
We're going to need the files shipped in Gazelle to continue, so let's start by cloning the Gazelle repository into the web server's root.

    rm -rf /var/www/localhost
    git clone http://github.com/WhatCD/Gazelle.git /var/www/localhost

## Initializing the database ##

    mysql -p < /var/www/localhost/gazelle.sql

## Set up sphinx.conf ##

    nano -w /var/www/localhost/sphinx.conf

Fill in the `sql_user` and `sql_pass` variables. The user can be root.

Make sure you set `sql_sock` to `/var/run/mysqld/mysqld.sock`.

Execute 

    mkdir -p /var/data/sphinx
    ln -s /var/www/localhost/sphinx.conf /etc/sphinx/sphinx.conf

## Initialize sphinx ##

    indexer -c /etc/sphinx/sphinx.conf --all

## Configuring Gazelle ##

### Copy the configuration template ### 
Run 

    cp /var/www/localhost/classes/config.{template,php}

### Edit the configuration file ###

Set the following variables according to the instructions:

1. `SITE_NAME` to `gazelle test`
2. `SITE_IP` to the IP address the machine is using. You can use the `ip addr` or `ifconfig` commands to find out which IP address you are using.
3. `SSL_SITE_URL` to `localhost`
4. `NONSSL_SITE_URL` to `localhost`
5. `SERVER_ROOT` to `/var/www/localhost`
6. `ANNOUNCE_URL` to `'http://'.NONSSL_SITE_URL.':34000'`
7. `ENCKEY` to a random keyboard smash or [something more random](https://www.grc.com/passwords.htm)
8. `SITE_SALT` **VERY IMPORTANT** that you set this. Use a [long, random string](https://www.grc.com/passwords.htm)
9. `SCHEDULE_KEY` Set this to a word or something. Randomness isn't that important.
10. `RSS_HASH` Set this one to a random string as well
11. `SQLLOGIN` Set this to the SQL username. `root` should work.
12. `SQLPASS` Set this to the SQL password you set earlier.
13. `SQLSOCK` Set this to `/var/run/mysqld/mysqld.sock`
14. `TRACKER_PORT` Set this to `34000`
15. `TRACKER_SECRET` Set this to a 32 character string. An easy way to get a 32 character string is to take the MD5 hash of something complicated. 

### Start memcached ###
You need to do this again if you reboot the machine.

    memcached -d -m 64 -s /var/run/memcached.sock -a 0777 -t16 -C -u root

### Set up cron jobs ###

    crontab -e

Set the following as contents for the file:

    0,15,30,45  *  *   *    *       /usr/bin/php /var/www/localhost/schedule.php SCHEDULE_KEY >> /root/schedule.log
    10,25,40,55 *  *   *    *       /usr/bin/php /var/www/localhost/peerupdate.php SCHEDULE_KEY >> /root/peerupdate.log
    *           *  *   *    *       /usr/bin/indexer -c /etc/sphinx/sphinx.conf --rotate delta
    5           *  *   *    *       /usr/bin/indexer -c /etc/sphinx/sphinx.conf --rotate --all

## Installing Ocelot ##
While not necessary for most development purposes, I'm going to install Ocelot now. 

### Install dependencies ###

    emerge boost mysql++ libev

### Unpack Ocelot ###

    tar jxf ocelot* && cd ocelot*

### Configuring Ocelot ###

#### Copy the configuration template ####
    
    cp config.cpp{.template,}

#### Change Ocelot settings ####
    
    nano -w config.cpp

Change the `mysql_username`, `mysql_password`, and `site_password` variables to the right values. 

### Compile ###
    ./configure
    make 

### Run ###
Switch to an alternative terminal (Alt + F2) (you may also use screen), log in,
and run

    /var/www/localhost/ocelot*/ocelot