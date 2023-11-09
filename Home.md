# Welcome to the radioweb wiki!
## Introduction
This is the web interface for the Raspberry Pi Internet radio software **radiod**.
It requires the Music Player Daemon (**MPD**) and the Bob Rathbone **radiod** software to be installed first.

The main web interface to the MPD player is called **O!MPD**: [https://ompd.pl/](https://ompd.pl/)

The **radiod** software can be found at [https://github.com/bobrathbone/piradio6](https://github.com/bobrathbone/piradio6)
## Installation
The source of **radioweb** is designed to be distributed as two debian packages (32-bit and 64-bit).
* radiodweb_3.0_armhf.deb - 32-bit system
* radiodweb_3.0_arm64.deb - 64-bit system
### Files
* setup.sh - Script to set up the build environment
* buildweb.sh - 32-bit build script
* buildweb64.sh - 64-bit build script  
* radiodweb - 32-bit package definition file
* radiodweb64 - 64-bit package definition file
* radioweb.postinst - Package post installation script
* radioweb.postrm - Dummy package removal script
* piradio_web.tar.gz - Web pages (O!MPD) Zipped archive 
* usr/var/lib/cgi-bin directory 

How to build the radiod web interface

1) Make a development directory and clone the radioweb software into it 
```
cd
mkdir -p develop/pi
cd develop/pi
git clone https://github.com/bobrathbone/radioweb
```
2) Run the setup script
```
cd radioweb
./setup.sh
```
3) When the setup script finishes setting up the build environment run the build.

Run `./build.sh` for the 32-bit system or `./build64.sh` for a 64-bit system

## Updating O!MPD from GitHub
```
cd
git clone https://github.com/ArturSierzant/OMPD/
mv OMPD ompd
tar -cvf ompd.tar ompd
cd /var/www/html
tar -xfv ~/ompd.tar
```

Amend login credentials in ompd/include/config.inc.php 
```
//  +------------------------------------------------------------------------+
//  | MySQL configuration                                                    |
//  +------------------------------------------------------------------------+
$cfg['mysqli_host']                 = '127.0.0.1';
$cfg['mysqli_db']                   = 'ompd';
$cfg['mysqli_user']                 = 'pi';
$cfg['mysqli_password']             = 'raspberry';
$cfg['mysqli_port']                 = '3306';
$cfg['mysqli_socket']               = '';
$cfg['mysqli_auto_create_db']       = true;
```

Amend menus to include 'Back' in OMPD top menu
```
    cd /var/www/htmlcd /var/www/html/ompd/skin
    ls
    dark_red  dark_wide  ompd_dark  ompd_darker  ompd_default  ompd_the_first  styles_inc.less
```
In each of the above directories you will find the top level menu
```
    cd ompd_default/
    sudo vi template.header.php
```
Find the following line
```
    <div id="fixedMenu">
```
Add the following line after 'favorites' menu item
```
        <td class="menu_top<?php echo ($cfg['menu'] == 'back') ? ' menu_top_selected' : ''; ?>" onclick="javascript: window.location.href='/index.php';">&nbsp;back</td>
```

Do this for each of the other schemes in the skin directory

Run a build to create new version 
---------------------------------
Save original package file piradio_web.tar.gz
``` 
    cd ~develop/pi/radioweb
    cp piradio_web.tar.gz ~/piradio_web.tar.gz.save
```
Make a backup of the changed web pages. 
```
    sudo tar -cvf newradioweb.tar /var/www/html /usr/lib/cgi-bin
```
Overwrite the development pages with the tested live pages
```
    cd ~develop/pi/radioweb
    tar -xvf newradioweb.tar
```
### Build new package
Change the version number in the radiodweb package definition file 
 
Create the new build
`./build.sh`
or
`./build64.sh `
depending on the system architecture.

***



