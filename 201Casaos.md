### [Docker/Home](./home)  
### Debian/Casaos.  
| | | | | |  
|:---|:---|:---|:---|:---|  
|1-Casaos|[2- Portainer](./202Portainer)|[3- Drupal](./203Drupal)|[4- Joomla](./204Joomla)|[5-Wordpress](./205Wordpress)|  
|[6-Xwiki](./206Xwiki)|[7- Mediawiki](./207Mediawiki)|[8- Httpd](./208Httpd)||  
  
  
| | |  
|:---|:---|  
|[Docker](./101Docker)|[Zimaos](./301Zimaos)|  
  
  
#  1. Casaos.  
  
Casaos installs on Debian stable.  
  
Debian13 .  
8 gigabytes of memory.  
50 gigabytes of disk space.  
10 gigabytes for `/var`.  
Updated on December 21, 2026.  
No sudo command.  
You are root for the installation.  
The firewall is ufw.  
`apt install ufw`  
  
This procedure is based on this example.  
  
Casaos ip :   `192.168.60.8/24`  
Docker version: `29.10.2`  
Casaos version: `v0.4.15`  
Your username: `teacher`  
Your home directory:`/home/teacher`  
  
## 1.1 Docker installation.  
 `https://docs.docker.com/engine/install/debian/`  
  
Run the following command to uninstall all conflicting packages:  
`apt remove $(dpkg --get-selections docker.io docker-compose docker-doc docker-buildx podman-docker containerd runc | cut -f1)`  
  
Set up Docker's apt repository.  
```  apt update  
apt install ca-certificates curl  
install -m 0755 -d /etc/apt/keyrings  
curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc  
chmod a+r /etc/apt/keyrings/docker.asc  
```  
 Add the repository to Apt sources:  
 `vi /etc/apt/sources.list.d/docker.sources`  
 ```  
Types: deb  
URIs: https://download.docker.com/linux/debian  
Suites: trixie  
Components: stable  
Architectures: amd64  
Signed-By: /etc/apt/keyrings/docker.asc  
 ```  
`apt update`  
  
To install the latest version, run:  
`apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin`  
  
After installation, verify that Docker is running:  
`systemctl status docker`  
  
 ## 1.2 Casaos installation.  
  
`curl -fsSL https://get.casaos.io| sudo bash`  
  
`http://192.168.60.8 (eth0)`.  
  
First access.  
`http://localhost` or `http://192.168.60.8`  
  
Username : `as you want`.  
Password and confirm password: `as you want`.  
Create.  
This version is `V0.4.15`.  
__No updates for CasaOS for a year__  
  
  
## 1.3 Firewall.  
Add a web rule, applicable only to your users.   
Example: 
Users subnet : `192.168.80.0/29`.  


Add these rules to the firewall.  
```  
ufw allow IN from 192.168.80.0/29 to any  app 'WWW full'
ufw allow in from 172.16.0.0/12 to 172.16.0.12/12  
ufw allow out from 172.16.0.0/12 to 172.16.0.12/12  
```  

 Docker automatically modifies the host's network routing (iptables or nftables)    
 to expose container ports, which bypasses standard firewall rules like UFW.  

Check docker firewall.  
`iptables -L DOCKER -n -v`   
or  
`iptables -L -n -v | grep DOCKER`   

Add crontab line for ufw enable.   
`vi /etc/crontab`  
```  
# Program for each boot  
@reboot root ufw enable  
```  
## 1.4 How Casaos works with apps.  
Casaos uses yaml scripts for custom mode.  
These scripts are "converted" to docker-compose.xml.  
The docker-compose.xml file is located `/var/lib/casaos/apps/<apps name>/docker-compose.xml`.  
You can install the apps  from the command line.  
` sudo docker compose -f /var/lib/casaos/apps/<apps name>/docker-compose.xml up`.  
You can also edit this docker-compose.xml.  
But I strongly advise you to make a backup.  
Because.. if you restart the installation from the graphical interface, this file will be rewritten.  
  
## 1.5 Casaos update.  
You should not accept Casaos updates without having made a backup.  
These folders are `/var/lib/casaos`  and  `/var/lib/docker` .  
