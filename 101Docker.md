### [Docker/Home](./home) 
### RedHat/Docker.  
  
|[1- Docker](./101Docker)|[2- Firewall](./102Firewall)|[3- Portainer](./103Portainer)|[4- Drupal](./104Drupal)|[5- Joomla](./105Joomla)|  
|:---|:---|:---|:---|:---|  
|[6-Wordpress](./106Wordpress)|[7-Xwiki](./107Xwiki)|[8- Mediawiki](./108Mediawiki)||  
|[Casaos](./201Casaos)|[Zimaos](./301Zimaos)|  
  
  
# 1. Docker.  
  
Docker is a set of platform as a service (PaaS) products that use __OS-level virtualization__  
to deliver software in packages called containers __(Wikipedia]__.  
For a Linux user, this is similar to an advanced chroot.  
  
## 1.1 Prerequisites.  
The VM Docker is a TemplateVM clone.  
See the installation of [TemplateVM](../../TemplateVM/wiki/01Installation).  
Server with GUI is installed (`dnf groupinstall "Server with GUI"`).  
The status of selinux is `permissive`.  
__`vi /etc/crontab`__  
```  
@reboot root setenforce 0  
```  
Reboot  the server to apply.  

## 1.2 Network configuration.  
This procedure is based on this example.  
  
Docker server ip :`192.168.60.55/24`  
Your username: `teacher`  
Your home directory:`/home/teacher`  
### 1.2.1  Change the name of the VM.  
Modify or create the following files.  
__`vi /etc/hosts`__  
```  
127.0.0.1   localhost localhost.localdomain localhost4 localhost4.localdomain4  
192.168.60.55  docker.ol26modk.com  docker  
```  
__`vi /etc/hostname`__  
```  
docker  
```  
__`vi /etc/sysconfig/network`__  
```  
# Created by anaconda  
networking=yes  
HOSTNAME=docker.ol26modk.com  
```  
### 1.2.2 Change network in static mode.  
Example:  
IP: __192.168.60.55/24__  
Gateway: __192.168.60.254__  
Name Server: __192.168.90.41__  
Search domain: __ol26modk.com__   
  
__`nmcli con mod eth0 ipv4.method "manual"  ipv4.addresses 192.168.60.55/24`__  
__`nmcli con mod eth0 ipv4.gateway 192.168.60.254`__  
__`nmcli con mod eth0 ipv4.dns 192.168.90.41`__  
__`nmcli con mod eth0 ipv4.dns-search  ol26modk.com`__  
  
To read the configuration of the eth0 network.  
 __`more /etc/NetworkManager/system-connections/eth0.nmconnection`__  
  
 Apply the new network configuration.  
  __`ifconfig eth0 0.0.0.0`__  
 __`systemctl restart NetworkManager`__  
 __`ip a`__  or __`ifconfig`__  
  
 Restart the Docker server.  
__`reboot`__  
  
## 1.3 Docker installation.  
The operating system is Red Hat 9.5  Enterprise.  
__`dnf -y install dnf-plugins-core`__   
__`dnf config-manager --add-repo https://download.docker.com/linux/rhel/docker-ce.repo`__  
  
__`dnf update`  
`dnf install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin`  
`systemctl start docker`  
`systemctl enable  docker`__  
  
See the docker version.  
__`docker --version`__  
```  
Docker version 27.3.1, build ce12230  
```  
Add your user to the docker group.  
__`usermod -aG docker teacher`  
`id teacher`__  
```  
uid=1000(<username>) gid=1000(<username>) groupes=1000(<username>),980(docker)  
```  
Docker gives  default permissions on volumes gid 33 for html and gid 999 for mysql.  
They are not the same gid  for Red Hat.  
To date, I have not found a solution.  
  
I need a user and group without logging for permissions on volume.  
  
Create a `www-dock`  and `mysql-dock`  user without home and nologin.  
By default user UIDs and group GIDs are limited to 999.  
__`vi /etc/login.defs`__  
Modify the lines.  
```  
SYS_UID_MAX            2010  
SYS_GID_MAX            2010  
```  
__`useradd --shell /usr/sbin/nologin  --system --uid 2001 --user-group --no-create-home  www-dock`  
`useradd --shell /usr/sbin/nologin  --system --uid 2002 --user-group --no-create-home  mysql-dock`__  
  
__`id  www-dock`__  
```  
uid=2001(www-dock) gid=2001(www-dock) groupes=2001(www-dock)  
```  
__`id mysql-dock`__  
```  
uid=2002(mysql-dock) gid=2002(mysql-dock) groupes=2002(mysql-dock)  
```  
## 1.4 Expand the var partition.  
Each Docker Instance takes 500m disc space on the `var` partition.  
To expand  the 4G disk space to 10G.  
__`lvdisplay /dev/vgl0/var`  
`lvextend -L+6G /dev/vgl0/var`  
`resize2fs /dev/vgl0/var`  
`lvdisplay /dev/vgl0/var`__  
  
