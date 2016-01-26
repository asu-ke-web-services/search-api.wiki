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

## Enable Additional Swap
This is a low-powered machine for testing, [adding swap](https://www.digitalocean.com/community/tutorials/how-to-add-swap-on-centos-7) will allow for better/faster results
- Create 2GB of Swap space
    - `sudo fallocate -l 2G /swapfile`
- Set swapfile to root read only
    - `sudo chmod 600 /swapfile`
- Set up the swap space
    - `sudo mkswap /swapfile`
- Enable swap on boot up
    - `sudo vi /etc/fstab`
    - Add the following to bottom of the file `/swapfile   swap    swap    sw  0   0 `

## Set up SSL Certificates & Configure Nginx

## Installing SOLR
- install java
    - `sudo yum install java-1.8.0-openjdk.x86_64`
