## Installation

```
lsb_release -a
sudo -s
echo "deb https://download.virtualbox.org/virtualbox/debian xenial contrib" >> /etc/apt/sources.list
wget -q https://www.virtualbox.org/download/oracle_vbox.asc -O- | sudo apt-key add -
sudo apt-get update
sudo apt-get install virtualbox-5.2
```

taken from [here](https://www.virtualbox.org/wiki/Linux_Downloads)


to run usb cnc machines you need to add user to groups

```
sudo adduser pavel vboxusers
sudo adduser pavel dialout
```

to share virtual machine between different users


## multiseat for Windows

http://www.ibik.ru/ru/

http://miniframe.com/#download



