# vdr-plugin-imonlcd

imonlcd is a plugin for the Video Disc Recorder and shows information about the current state of VDR on iMON LCD.

![g1](https://user-images.githubusercontent.com/4208120/174639805-9fff5c9d-8b30-49e8-9735-edf75070999e.png)

# Install LIRC kernel module lirc_imon:

You need installed kernel module _lirc_imon_ installed to use the iMon LCD. This module are provided by LIRC (which will also allow you to use the IR receiver that is built into the screen). From 2.6.36 all lirc kernel drivers are already included in the linux kernel. But kernel module _lirc_imon_ has now a new kernel module-name _imon_. For recent kernels please use lirc-0.9.0 or newer which is only compatible with the in-kernel drivers.

Other software like LCDproc should not be used, it could locking the device access. 

## Install LIRC

Version 0.8.7 or newer of LIRC is required for support of the iMON LCD. For a current CVS version you need to have the CVS client installed and then you can issue the following commands:

<pre>
  #> cvs -d:pserver:anonymous@lirc.cvs.sourceforge.net:/cvsroot/lirc login
  #> cvs -z8 -d:pserver:anonymous@lirc.cvs.sourceforge.net:/cvsroot/lirc co lirc
  #> cd lirc
  #> ./autogen.sh
  #> ./setup.sh
</pre>

If you have any errors at this point, make sure you've installed all the prerequisite build tools. At this you'll be at the "setup" menu for LIRC. You'll need to choose "Driver Configuration" then 
  
<pre>
  "USB Devices" then "Soundgraph iMON IR/LCD". 
</pre>

Choose OK, then "Save configuration & run configure" to run the configure script. Once that finishes, run the following commands to install the modules:

<pre>
  #> make
  #> make install
  #> modprobe lirc_imon # only older kernel prior 2.6.36
  #> modprobe imon # use this on newer kernel-releases like 2.6.36
</pre>

At this point, you've got LIRC installed, and you might like to take some time to set up your remote (if you've got one). 
That step is outside the scope of these instructions, so I'll just skip that and move on to install vdr-plugin-imonlcd now.


## Draft of assignment of states to display

![imonlcd](https://user-images.githubusercontent.com/4208120/174639909-dde92223-4834-41ef-87cf-b56f10944abf.png)


# Install vdr-plugin-imonlcd:

Unpack the vdr-plugin-imonlcd tarball to $VDRSOURCE/PLUGINS/src directory. 
Variable $VDRSOURCE stands for a directory, where source archive of VDR package was be decompressed. 

<pre>
  #> cd $VDRSOURCE/PLUGINS/src
  #> tar -xzvf vdr-imonlcd-0.0.1.tgz
  #> ln -s imonlcd-0.0.1 imon
</pre>

## Compile the plugin (from VDR's source directory)

Change the working directory to VDR source root and compile this plugin like all other VDR plugins.

<pre>
  #> cd $VDRSOURCE
  #> make plugins
</pre>

After everything has been compiled without errors, copy the plugin to their target directory.

<pre>
  #> make install
</pre>

## Check follow requirements 

* kernel module is loaded (lirc_imon or imon)
* /dev/lcd0 still exits
* /dev/lcd0 is writable

To determine need protocol to communicate with liquid crystal display, known values

* 0038 - For LCD with ID 15c2:0038 SoundGraph Inc (default)
* ffdc - For LCD with ID 15c2:ffdc SoundGraph Inc

It should be noted that Vacuum fluorescent display _(16x2 character text-only)_ with same id 15c2:ffdc will not be supported.

<pre>
  #> lsusb | grep 15c2
  Bus 002 Device 002: ID 15c2:0038 SoundGraph Inc. 
</pre>

  or by udev      
<pre>
  #> udevinfo -a -n /dev/lcd0 \
  | grep -2 'ATTRS{idVendor}=="15c2"' \
  | grep ATTRS{idProduct} | cut -d '=' -f 3
  "0038"
</pre>


## Start VDR with the plugin.

You have to specify the device and protocol of your display in the config file on the command line.
Possible options are:
<pre>
     -d DEV,   --device=DEV      sets the lcd-device to other device than /dev/lcd0
     -p MODE,  --protocol=MODE   sets the protocol of lcd-device
                          0038 - For LCD with ID 15c2:0038 SoundGraph Inc (default)
                          ffdc - For LCD with ID 15c2:ffdc SoundGraph Inc
</pre>

   Examples:
<pre>
     vdr -P'imonlcd'
     vdr -P'imonlcd -d /dev/lcd0 -p ffdc'
</pre>

## Direct access to developer sources

Git-Repository (read only):

<pre>
     git clone https://github.com/vdr-projects/vdr-plugin-imonlcd.git
</pre>

## Workaround if display powerup after shutdown

On some mainboard the backlight of imon-display goes on after shutdown:

http://www.spinics.net/lists/linux-usb/msg35958.html

http://www.vdr-portal.de/board18-vdr-hardware/board11-lcds/p922958-imon-lcd-abschalten-nach-shutdown-klappt-nicht/#post922958
