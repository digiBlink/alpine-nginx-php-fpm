# digiblink/alpine-nginx-php-fpm Container Image

Maintained by [digiBlink](https://digiblink.eu)

Container with:

* Alpine Linux 3.24 (with latest security updates)
* nginx 1.30.7-r0
* PHP-FPM 8.4.28 (all necessary extensions to be ready for Wordpress deployment)
* WP-CLI 2.12.0
* git, bash

> Package versions above reflect the Alpine 3.24 security revisions current at
> build time; each rebuild (`apk upgrade` + base image bump) pulls the latest
> patched nginx and OpenSSL. `openssh` is not installed — the SSH server is
> never exposed and nothing in the image needs the client.

## Usage

To get it running just enter:

`docker run -d --name your_container -v /sites/yourdomain.com:/DATA -p 80:80 -t ghcr.io/digiblink/alpine-nginx-php-fpm`

After that you can use BusyBox bash, to log into container and use [WP-CLI](http://wp-cli.org), to install [WordPress](https://wordpress.org):

`docker exec -ti your_container bash`

After logging in to manage WordPress issue following commands:

```
su www-data
cd /DATA/htdocs/current
wp-cli
```
