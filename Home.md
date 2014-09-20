Welcome to the Remmina wiki!

This pages is for developers and tester of the next release of Remmina.

## CURRENT STATUS ##

The master branch of FreeRDP/Remmina is broken, just don't try to compile it.

Please use the gtk3 branch of FreeRDP/Remmina repository.

Also don't try to compile against freerdp 1.0, it's too old. Remmina currently compiles only with the latest FreeRDP repository master branch.

## REMMINA COMPILATION GUIDES ##

* How to compile on Ubuntu 14.04: [Compile-on-Ubuntu-14.04](Compile-on-Ubuntu-14.04)
* How to compile on Fedora 20: [Compile-on-Fedora-20](Compile-on-Fedora-20)
* For Debian 7.6 you can use the Ubuntu guide, but you must disable SSH with -DWITH_LIBSSH=OFF when executing cmake. libssh provided with debian 7 (v 5.4) is older than the needed version 6.x.

## PPA For Ubuntu and some derivatives ##
The last compiled PPA is here: [Latest temporary PPA](https://launchpad.net/%7E9v-shaun-42/+archive/ubuntu/remmina-giox069)

