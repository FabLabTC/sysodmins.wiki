Список добавленного софта:

* [Etcher](http://www.omgubuntu.co.uk/2017/05/how-to-install-etcher-on-ubuntu)
* [WoeUSB](https://github.com/slacka/WoeUSB)
* [Inkscape](https://launchpad.net/~inkscape.dev/+archive/ubuntu/stable) + plugins
* Camotics
* FreeCAD
* OpenSCAD
* QCAD
* GIMP
* [Atom](https://flight-manual.atom.io/getting-started/sections/installing-atom/#platform-linux)
* VLC
* Opera
* Arduino IDE + [esp8266 библиотеки](https://github.com/esp8266/Arduino)
* Chrome
* Tor Browser
* Telegram
* [Docker](https://docs.docker.com/engine/installation/linux/docker-ce/ubuntu/)
* [Docker-compose](https://github.com/docker/compose/releases)
* nmap
* cpanminus
* build-essential
* python-pip
* openvpn
* aptitude
* [linphone](https://launchpad.net/~linphone/+archive/ubuntu/release)
* openconnect
* [davfs2](https://yandex.ru/support/disk/webdav/webdav-linux.html)
* jre (openjdk)
* [VirtualBox](Virtualbox)
* [Platform.io IDE](http://platformio.org/platformio-ide)
* [pdfsam](https://pdfsam.org/)
* [Cura](https://launchpad.net/~thopiekar/+archive/ubuntu/cura)
* [neofetch](https://github.com/dylanaraps/neofetch)
* screen
* [WireShark](https://launchpad.net/~wireshark-dev/+archive/ubuntu/stable)
* [pastebinit](https://help.ubuntu.com/community/Pastebinit) 
* kazam (для записи экрана)
* shutter (для скриншотов и быстрой выкладки)
* [SafeEyes](https://github.com/slgobinath/SafeEyes)
* Handbrake видео конвертер

Also:

Some of disk [usage indicators](https://www.linuxslaves.com/2016/11/disks-indicator-applets-ubuntu-linux.html) - uDisks/SpaceView/Diskman

* Disk usage indicator 

Добавить привилегии гостевым пользователям:

1) Сеть, через GUI Network manager: https://askubuntu.com/questions/894750/allow-a-guest-session-wifi-access-with-no-users-logged-in

2) Съемные носители

New user: `useradd -G plugdev fablab`

`sudo usermod -a -G groupName userName`

`sudo usermod -a -G plugdev fablab`

`sudo usermod -a -G netdev fablab`

Либо создать пользователя `fablab-user` без пароля и добавить все эти привилегии ему

Полная инфа по привилегиям: https://wiki.ubuntu.com/Security/Privileges