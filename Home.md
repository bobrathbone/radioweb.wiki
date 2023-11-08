# Welcome to the radioweb wiki!
## Introduction
This is the web interface for the Raspberry Pi Internet radio software **radiod**.
It requires the Music Player Daemon (**MPD**) and the Bob Rathbone **radiod** software to be installed first.
The main web interface to the MPD player is called **O!MPD**: [https://ompd.pl/](https://ompd.pl/)
The **radiod** software can be found at [https://github.com/bobrathbone/piradio6](https://github.com/bobrathbone/piradio6)
## Installation
The source of **radioweb** is designed to be distributed as two debian packages (32-bit and 64-bit).
radiodweb_3.0_armhf.deb - 32-bit system
radiodweb_3.0_arm64.deb - 64-bit system
### Files
* buildweb.sh - 32-bit build script
* buildweb64.sh - 64-bit build script  
* radiodweb - 32-bit package definition file
* radiodweb64 - 64-bit package definition file
* radioweb.postinst - Package post installation script
* radioweb.postrm - Dummy package removal script
* piradio_web.tar.gz - Web pages (O!MPD) Zipped archive 
* usr/var/lib/cgi-bin directory 

