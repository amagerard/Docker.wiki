---
title: 05Portainer
description: 
published: true
date: 2024-12-25T18:25:48.385Z
tags: 
editor: markdown
dateCreated: 2024-12-15T13:15:11.936Z
---

# 5. Portainer. 

### [RedHat](../../TemplateVM/wiki/home)   
### RedHat/Docker.  
  
|[1- Installation](./01Installation)|[2- Drupal](./02Drupal)|[3- Joomla](./03Joomla)|[4-Wordpress](./04Wordpress)|  
|:---|:---|:---|:---|  
|[5- Portainer](./05Portainer)|[6-Xwiki](./06Xwiki)|[7- Mediawiki](./07Mediawiki)||  

## 5.1 Portainer.  
As it is written on the official website `https://www.portainer.io/` Portainer is effortless container management for Docker.  
But it's not free.   
Home & Student license cost $149/year.  
Fortunately there is a free community version  Portainer CE.  
`https://docs.portainer.io/start/install-ce/server/docker`  
There are many websites with advertising to present Portainer.  

## 5.2 Installation.  
`docker volume create portainer_data`  
Search for the latest version of Portainer-ce.  
`https://hub.docker.com/r/portainer/portainer-ce/tags`  
At 1 December 2024 this is version 2.21.0.  
2.21 is the first Long Term Support, or "LTS", release of Portainer.  
`docker run -d -p 8000:8000 -p 9000:9000 -p 9443:9443 --name portainer --restart=always -v /var/run/docker.sock:/var/run/docker.sock -v portainer_data:/data portainer/portainer-ce:2.21.0`  
## 5.3 First access Portainer.  
### 5.3.1 Add this rule to the firewall.  
`ufw allow in from any to any port 9000`  

### 5.3.2 Launch Portainer.  
 In this example, Docker IP Server is `192.168.60.55`.  
`http://192.168.60.55:9000`  
username: admin
The password must be at least 12 characters long.  
Create user. 

`Get Started`  
Clic on local Environments.  

At the left, you have :
- Containers.  
- Networks.  
- Volumes.  


## 5.4 Container logs.  
Launch Portainer.  
In  my example,Docker IP server  is `192.168.60.55`.  
`http:192.168.60.55:9000`    

Click on local Environments.  

At the left, you have :
- Containers.  
- Networks.  
- Volumes.  


Select Container.
Choose your container.  
Example : cnt_wps_wb_1 
You have "Quick Actions"  with 5 items.  
- logs 
It's for me.  
- inspect
For advanced users.  
- stats 
For stats lovers.  
- exec Console
Don't use.  
- Attach console 
Don't use. 

The logs, give you messages when everything is going wrong or when everything is going well.  

Example:
- for a web type container, you have when everything is going well.  
```  
Command line: 'apache2 -D FOREGROUND'
```  
- for a db  type container, you have when everything is going well.
```  
socket: '/run/mysqld/mysqld.sock'  port: 3306  mariadb.org binary distribution  
```  











