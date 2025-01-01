### [Home](../../TemplateVM/wiki/home)  
### Zimaos.  
  
|[1-Zimaos ](./301Casaos)|[2- Portainer](./302Portainer)|[3- Drupal](./303Drupal)|[4- Joomla](./304Joomla)|[5-Wordpress](./305Wordpress)|  
|:---|:---|:---|:---|:---|  
|[6-Xwiki](./306Xwiki)|[7- Mediawiki](./307Mediawiki)|[8- Httpd](./308Httpd)||  
|[Docker](./101Docker)|[Casaos](./201Casaos)|  
  
  
  
  
  
#  1. Zimaos.  
  
Zimaos wants to be a personal cloud operating system.  
Management is mainly with the web interface.  
The zimaos team gives you root access but it is very limited.  
I do not recommend modifying with the command line.  
  
  
This procedure is based on this example.  
  
Zimaos ip : `192.168.60.9/24`  
Zimaos version: `1.3.1-beta1`  
This version is compatible with my Casaos yaml scripts.  
  
## 1.1 Zimaos  installation.  
`https://github.com/IceWhaleTech/ZimaOS`.  
  
For me all zimaos versions are beta.  
  
Zimaos version 1.2.5 is compatible with my Casaos yaml scripts.  
From Zimaos version 1.3, to 1.3.0.2  you have to change the url of the application icon and the title of the instance.  
Why?  
It's Beta.  
  
Please follow the creation of the USB key with BalenaEtcher under Ubuntu  
or Debian with gui.  
  
### 1.1.1 Creation of the Zimaos VM.  
`Vmware workstation Pro version 17.5.2`.  
Guest Operating System : `Debian 12 x 64bit`.  
Firmware Type: `EFI`.  
Hard disk : `40G SATA  or NVME`.  
Network : `Bridge`.  
Memory : `8G`.  
  
First boot on firmware : `Power and Power on to the firmware`.  
Plug your Usb Key : `Removable device and connected your usb key`.  
Abrupt shutdown of the VM : `Power and Shutdown Guest`.  
Second Boot on firmware : `Power and Power on to the firmware`.  
Change boot order on disk first.  
Choose to boot on the key.  
Next is the Zimaos installation guide.  
  
  
### 1.1.2 First access.  
`http://192.168.60.9`  
Choose `Language`.  
`Accept the privacy policy`.  
Username : `as you want`.  
Password and confirm password: `as you want`.  
Create.  
Start `Dashboard`.  
This version is `1.3.1-beta1`.  
  
## 1.2 How Zimaos works with apps.  
Zimaos uses yaml scripts for custom mode.  
These scripts are "converted" to docker-compose.xml.  
The docker-compose.xml file is located `/var/lib/casaos/apps/<apps name>/docker-compose.xml`.  
You can install the apps  from the command line.  
` docker compose -f /var/lib/casaos/apps/<apps name>/docker-compose.xml up`.  
You can also edit this docker-compose.xml.  
But I strongly advise you to make a backup.  
Because.. if you restart the installation from the graphical interface, this file will be rewritten.  
  
## 1.3 Zimaos update.  
You should not accept Zimaos updates without having made a complete backup of your VM.  
  
## 1.4 root.  
The default keyboard is qwerty.  
Alt F2 for root access.  
The command line to change keyboard is `loadkeys <country> ( two characters) `.  
Change `Passwd root` first.  
