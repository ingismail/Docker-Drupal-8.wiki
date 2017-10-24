# Docker Drupal 8 (PHP7-FPM - NGINX - MySQL - ELK) #

![dockerdurpal.png](https://bitbucket.org/repo/ao4nKd/images/2379483453-dockerdurpal.png)



[6 Reasons To Deploy Drupal 8 With Docker (+How To Guide)](https://blog.wodby.com/6-reasons-to-deploy-drupal-8-with-docker-how-to-guide-b2f073e61672#.p8kfbfrmy)

http://fr.slideshare.net/ricardoamaro/automate-drupal-deployments-with-linux-containers-docker-and-vagrant


* Docker is a solution from dotCloud, which simplifies and improves the process of creating and managing Linux containers for **Linux , MAC and Windows** hosts.

* Vagrant 1.1+ lxc plugin allows it to control and provision Linux Containers as an alternative to the built in (and heavy) Vagrant VirtualBox provider for **Linux** hosts..



* https://www.ostraining.com/blog/drupal/docker/
* http://tech.osteel.me/posts/2015/12/18/from-vagrant-to-docker-how-to-use-docker-for-local-web-development.html
* https://alankent.me/2016/04/22/vagrant-vs-docker-for-development/
* https://www.ociweb.com/resources/publications/sett/march-2015-docker-vs-vagrant/
* https://www.upguard.com/articles/docker-vs-vagrant
* https://www.reddit.com/r/devops/comments/48uert/docker_vs_vagrant_for_performance_on_macbook/
* https://www.quora.com/What-is-the-difference-between-Docker-and-Vagrant-When-should-you-use-each-one
* https://caleblloyd.com/hardware/docker-performance-bare-metal-vs-virtual/
* https://github.com/wsargent/docker-cheat-sheet


*Branche 00.00.01*

I Succeed to install a project Durpal 8 with volumes on Docker 

We have the docker-compose.yml :


```
#!shell

version: '2'

services:
    db:
        image: mysql
        volumes:
            - "./.data/db:/var/lib/mysql"
        environment:
            MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}
            MYSQL_DATABASE: ${MYSQL_DATABASE}
            MYSQL_USER: ${MYSQL_USER}
            MYSQL_PASSWORD: ${MYSQL_PASSWORD}
    php:
        build: php7-fpm
        ports:
            - 9001:9000
        volumes:
            - ${DRUPAL_APP_PATH}:/var/www/drupal
    phpmyadmin:
        image: phpmyadmin/phpmyadmin
        ports:
            - "8083:80"
    storage-drupal:
        image: drupal:8
        volumes:
            - /var/www/html/modules
            - /var/www/html/profiles
            - /var/www/html/themes
            - /var/www/html/sites
    storage-mysql:
        image: mysql
        volumes:
            - /var/lib/mysql
```


```
#!shell

docker-compose ps

            Name                           Command               State            Ports          
------------------------------------------------------------------------------------------------
drupaldocker_db_1               docker-entrypoint.sh mysqld      Up       3306/tcp               
drupaldocker_php_1              docker-php-entrypoint php-fpm    Up       0.0.0.0:9001->9000/tcp 
drupaldocker_phpmyadmin_1       /run.sh phpmyadmin               Up       0.0.0.0:8083->80/tcp   
drupaldocker_storage-drupal_1   docker-php-entrypoint apac ...   Up       80/tcp     
            
docker inspect drupaldocker_storage-drupal_1 | grep IPA
            "SecondaryIPAddresses": null,
            "IPAddress": "",
                    "IPAMConfig": null,
                    "IPAddress": "172.21.0.6",
```

The result is :

![dockerDrupal8.png](https://bitbucket.org/repo/ao4nKd/images/874352948-dockerDrupal8.png).



As someone pointed out in the comments, the docker-compose file you provided is very relevant to your question.

The documentation for links in docker-compose files says


```
#!shell

    Containers for the linked service will be reachable at a hostname identical to the alias, or the service name if no alias was specified.
```


In your case, the database container is named **db**, so resolving db host from the PHP container should point you at the MySQL container. Replacing **localhost** with **db** in your configuration file should allow the PHP container to connect to MySQL.

![impek.png](https://bitbucket.org/repo/ao4nKd/images/3005164625-impek.png)

![resolved.png](https://bitbucket.org/repo/ao4nKd/images/768219912-resolved.png)
