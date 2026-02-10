This document explains how to compile munt (MT-32 emulator) for batocera v42 x86_64

My build environment is Debian 12  based.  Unfortunately, I installed all the required development packages sometime ago, so I don't recall exactly what's on it at the moment



[munt32emu/READM.md](https://github.com/munt/munt/blob/master/mt32emu/README.md)



> Besides, an external sample rate conversion library may be used as an optional dependency to facilitate converting the synthesiser output to any desired sample rate. By default, an internal implementation provides this function. This can be overridden by disabling the build option `libmt32emu_WITH_INTERNAL_RESAMPLER`. The following sample rate conversion libraries are supported directly:
> 
> 1. libsoxr - The SoX Resampler library - to perform fast and high quality sample rate conversion @ http://sourceforge.net/projects/soxr/
> 
> 2. libsamplerate - Secret Rabbit Code - Sample Rate Converter that is widely available @ http://www.mega-nerd.com/SRC/



For this reason, I choose to compile SoX as well



# Step 1 : Compile SoX

* clone the repo

> git clone https://github.com/chirlu/soxr.git

* cd into it

> cd soxr

* create build directory (this is where the compilation will happen)

> mkdir build
> 
> cd build

* build configuration.  I decided to build static library, as I don't really know how share library would work in batocera.  

> cmake -Wno-dev -DBUILD_SHARED_LIBS:BOOL=OFF -DCMAKE_BUILD_TYPE=Release ..

* compile SoX

> make

* install SoX.  This is required so subsequent build (Munt) can find it.  I use sudo because I am not building it as root user

> sudo make install



# Step 2 : Compile munt

Turns out munt has two components : library and application

mt32emu is the library

per conversation in batocera discord, suggestion is to build mt32emu_alsadrv (this is the application)

* clone the munt repo

> git clone https://github.com/munt/munt.git

* cd into mt32emu

> cd munt/mt32emu

* create build directory (this is where the compilation will happen)

> mkdir build
> 
> cd build

* build configuration. I decided to build static library, as I don't really know how share library would work in batocera.

`

-Dlibmt32emu_WITH_INTERNAL_RESAMPLER:BOOL=OFF  This is the magic sauce that will try to locate SoX in your system



`



> cmake -Wno-dev -Dlibmt32emu_WITH_INTERNAL_RESAMPLER:BOOL=OFF -DBUILD_SHARED_LIBS:BOOL=OFF -DCMAKE_BUILD_TYPE:STRING=Release ..

* Time to build

> make

* and install.  This is required so subsequent build (mt32emu_alsadrv) can find it. I use sudo because I am not building it as root user

> sudo make install

* now go back to the root of this munt source tree

> cd ../..

* and cd into mt32emu_alsadrv

> cd mt32emu_alsadrv

By default, this will build mt32d xmt32

mt32d is the console application

xmt32 I assume is the GUI equivalent.  Since I don't need the GUI, and I don't want to install the necessary build dependency pacakges, I choose to build only mt32d

> make mt32d



Now its time to copy the 2 files in this repo into your batocera system

Make sure both file's permission is at least 555 (r-xr-xr-x)

To not duplicate file, I am configuring mt32d to pickup MT32 ROM from Scummvm BIOS path.  You are welcome to change this path in mt32Service that will work for your setup



Now we need to enable this new custom service in batocera

> [root@BATOCERA ~]# batocera-services list |grep mt32
> mt32Service;-
> [root@BATOCERA ~]# batocera-services enable mt32Service
> [root@BATOCERA ~]# batocera-services list |grep mt32
> mt32Service;*
> [root@BATOCERA ~]#



and then start it

> [root@BATOCERA ~]# ps -ef |grep mt32
> root      5684  3106  0 23:33 pts/0    00:00:00 grep mt32
> [root@BATOCERA ~]# batocera-services start mt32Service
> [root@BATOCERA ~]# MT-32 emulator ALSA address is 128:0
> Buffer resize: Requested 40 msec got 40 msec / 60 periods
> Set thread priority to -20
> Starting MT-32 core
> Set thread priority to -20
> MT-32 emulator ready
> 
> [root@BATOCERA ~]# ps -ef |grep mt32
> root      5700     1  0 23:33 pts/0    00:00:00 /bin/bash /userdata/system/services/mt32Service start
> root      5701  5700  1 23:33 pts/0    00:00:00 /userdata/bios/mt32d -g 4.0 -f /userdata/bios/scummvm/extra/ -o 2
> root      5712  3106  0 23:34 pts/0    00:00:00 grep mt32
> [root@BATOCERA ~]#



Final configuration is in retroarch

startup your game (x68000 Final Fight in my case)

once it's running,

* go into retroarch core config (hotkey + South in my case)

* goto Settings/Audio/MIDI/Output, and set it ti GM Emulation

* then goto Main Menu/Configuration FIle/Save Current Configuration



and you are all done

I am not sure if you need to restart core for it to pickup the new MIDI config, but it doesn't hurt to do it



# Issue

Even with everything I have now, mt32d still does not start after reboot, so I have to manually run this command in ssh session once batocera is up

> batocera-services start mt32Service



Hopefully I figure this out soon


