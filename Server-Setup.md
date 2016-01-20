# Server Details
The initial development box is on a Digital Ocean Droplet with
* 512MB
* 1 Core
* 20GB SSD Disk
* 1TB Transfer

## Operating System
* CentOS 7

## Installed Software
* NGINX
* SOLR Search

# Server Set Up
## Installing Nginx
See full documentation with additional details [here](https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-centos-7)

- Enable EPEL Repository
    `sudo yum install epel-release`

- Install NGINX
    `sudo yum install nginx`

- Start NGINX
    `sudo systemctl start nginx`

## Installing SOLR