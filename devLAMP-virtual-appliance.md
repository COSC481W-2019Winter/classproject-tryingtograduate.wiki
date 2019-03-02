To make testing the Carrier Pigeon web application easier, we have built an Ubuntu LAMP virtual appliance.
The appliance can be downloaded [here](https://emich0-my.sharepoint.com/:u:/r/personal/jpeck3_emich_edu/Documents/devlamp/ubuntu-18.04-LAMP.ova?csf=1&e=A9aCPL). The appliance has the git repository cloned, and the database schema in place. The Apache web server is hosting the the WebPage sub directory of the repository (/home/dev/classproject-tryingtograduate/WebPage.)
#### Oracle VirtualBox
##### download:
* [Windows](https://download.virtualbox.org/virtualbox/6.0.4/VirtualBox-6.0.4-128413-Win.exe)
* [OSX](https://download.virtualbox.org/virtualbox/6.0.4/VirtualBox-6.0.4-128413-OSX.dmg)
* [Linux](https://www.virtualbox.org/wiki/Linux_Downloads)

Please download and install the [VirtualBox extension pack](https://download.virtualbox.org/virtualbox/6.0.4/Oracle_VM_VirtualBox_Extension_Pack-6.0.4.vbox-extpack) after completing the main installation.

More information about VirtualBox can be found [here](https://www.virtualbox.org/wiki/Documentation).
#### Console Login
username: dev

password: dev
#### MariaDB
root password: dev

MySQL shell: `sudo mysql -u root -pdev`.
#### Accessing the web server from the host machine
[http://127.0.0.1:8080](http://127.0.0.1:8080)
#### SSH/SFTP access from the host machine
##### Windows PuTTY
Host Name (or IP address): 127.0.0.1

Port: 2222

Username: dev

Password: dev

##### Windows FileZilla
Host: sftp://127.0.0.1
Username: dev

Password: dev

Port: 2222

##### Windows PowerShell/OSX/Linux
`ssh -l dev -p 2222 127.0.0.1`

#### Git
Push updates from the appliance to GitHub is not a recommend. However, it will work as long as the ssh public key (/home/dev/.ssh/id_rsa.pub) is valid and registered. If you wish to push updates to GitHub using the appliance please delete the public and private ssh keys (id_rsa, id_rsa.pub) and run `ssh-keygen` to create new ones. Then copy the contents of the new id_rsa.pub file to your GitHub SSH Keys.
More information about git and the git CLI can be found [here](https://git-scm.com/doc).
