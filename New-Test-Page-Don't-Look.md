Mocha CFW/ redNAND

~**Under Construction**~

## IOSUhax

So now that we have installed Haxchi, it's now much easier to boot whatever homebrew we want. For some people, just having the homebrew launcher accessible through the system menu is enough, but you're here because you want to go a bit deeper down this rabbit hole. Instead of the homebrew channel, let's boot IOSUhax!

IOSUhax let's us do a lot of things. For advanced users, this is a great tool to peek and poke at the inner file system of the Wii U. For everyone else, this helps us play games! After we're done here, we'll be able to install/ play games from out of our region, install eShop exclusive games, install virtual console titles, and install DLC that were not previously downloaded/ purchased from Nintendo's online store.

So let's get down to it. The most ideal thing we can do is utilize something called **Mocha CFW**.

### Mocha CFW



So let's get down to it. We can either go one of two ways with this: 

### [Dimok's Simple Signature Check Patcher](http://wiiubru.com/appstore/zips/sigpatcher2sysmenu.zip)
This uses IOSUhax to patch the system menu (sysNAND) so we can do all sorts of cool stuff. More specifically - this will patch signature checks, meaning we can run whatever we want without having genuine permissions. Games that don't match your Wii U's region will also run!

* If you have already took the time to go through my [starter pack set-up guide](https://github.com/FlimFlam69/WiiUTutorial/wiki/0:-Starter-Pack), then you already have the latest version of Dimok's Simple Signature Check Patcher.

### [redNAND](https://drive.google.com/open?id=0BzJAGHWBJ_5sejkycGdDemQtc3M) 
redNAND is short for 'Redirected NAND'. Simply put, it's your system menu running on your SD card instead of internally in the Wii U - with all the same features as Dimok's Simple Signature Check Patcher. This means if you install something bad or screw up royally, it's okay! Your Wii U isn't a brick, you just screwed up the files on the SD card.
* For 8gb Wii U models, this requires a 16gb+ SD card
* For 32gb Wii U models, this requires a 64gb+ SD card


* **NOTE:** vWii **will not work** if you try to access it from redNAND. Also, vWii virtual console games **will not work** on redNAND. However, you can access vWii and play vWii virtual console games when using Dimok's Simple Signature Check Patcher.

###### *Last Compiled: 11/28/2016*

--------------------------------------------------------------------------

**Odds are low, but you can potentially brick your Wii U by attempting to use redNAND. Proceed with caution. I am not responsible for any bricks that you may cause.**

--------------------------------------------------------------------------

Above, I've linked you to Dimok's Simple Signature Check Patcher and a pre-compiled image for redNAND. Choose which one you'd like to go with and keep reading! 

* If you would like to compile a redNAND/ CFW image yourself, instructions on how to do that are outlined in the [/r/WiiUHacks Wiki.](https://www.reddit.com/r/WiiUHacks/wiki/compile_iosuhax)

&nbsp;

## Modifying Haxchi

In the [last section](https://github.com/FlimFlam69/WiiUTutorial/wiki/3:-Installing-Haxchi), we installed Haxchi and it was configured by default to load the Homebrew Launcher. We're going to change that to load into either [Dimok's Simple Signature Check Patcher](https://github.com/FlimFlam69/WiiUTutorial/wiki/4:-Installing-IOSUhax#haxchi-for-dimoks-simple-signature-check-patcher) or [redNAND](https://github.com/FlimFlam69/WiiUTutorial/wiki/4:-Installing-IOSUhax#haxchi-for-rednand) (whatever you chose).

* *I'm writing this assuming that you have already installed Haxchi and still have the tools that were used. If not, take the time to set up your SD card with the Haxchi Installer as instructed by the [starter pack setup guide](https://github.com/FlimFlam69/WiiUTutorial/wiki/0:-Starter-Pack).*

&nbsp;

### Haxchi for Dimok's Simple Signature Check Patcher

* **NOTE:** If you have taken the time to setup your SD card as instructed by the [starter pack setup guide](https://github.com/FlimFlam69/WiiUTutorial/wiki/0:-Starter-Pack), then you can skip to **Step 2**

**Step 1)** Make a folder in the following directory on your SD card:

* SD:\wiiu\apps

Name it 'sigpatcher2sysmenu'. Put the 'sign_patcher.elf' you downloaded in the last step in this new folder you just made. Now your SD card should look like this:

* SD:\wiiu\apps\sigpatcher2sysmenu\sign_patcher.elf

**Step 2)** Download my modified [config.txt](https://drive.google.com/open?id=0BzJAGHWBJ_5sa2dTdDVfdDY0V0U)

**Step 3)** Replace the 'config.txt' located in the 'haxchi' folder on the root of the SD card with the one you just downloaded.

**Step 4)** Put the SD card into the SD Card slot in your Wii U.

**Step 5)** Turn on your Wii U, and get to the [Homebrew Launcher](https://github.com/FlimFlam69/WiiUTutorial/wiki/2:-Preparing-&-Running-the-Kernel-Exploit) using your preferred method. (If you've been following the guide up until this point, you should be able to use Haxchi to get to the Homebrew Launcher.)

**Step 6)** Run the Haxchi Installer

**Step 7)** Select the DS virtual console game that you're using (for Haxchi) and install Haxchi. After this is complete, it will bring you back into the system menu.

If successful, you won't be booting into the homebrew launcher anymore. It will proceed to launch the system menu. Congratulations, you've launched Dimok's Simple Signature Check Patcher!

* **NOTE:** Holding '**A**' while the Haxchi title is booting up will now bring you to the homebrew launcher.

&nbsp;

### Haxchi for redNAND

* *I'm writing this assuming that you have already installed Haxchi and still have the tools that were used. If not, take the time to set up your SD card with the Haxchi Installer as instructed by the [starter pack setup guide](https://github.com/FlimFlam69/WiiUTutorial/wiki/0:-Starter-Pack).*

**Step 1)** Put the '[fw.img](https://drive.google.com/open?id=0BzJAGHWBJ_5sejkycGdDemQtc3M)' you downloaded above onto the root of your SD card.

**Step 2)** Download my modified [config.txt for redNAND](https://drive.google.com/open?id=0BzJAGHWBJ_5sRlhjMG41QVhqTEE)

**Step 3)** Replace the 'config.txt' located in the 'haxchi' folder on the root of the SD card with the one you just downloaded.

**Step 4)** Backup all of the contents of your SD card to your computer **now.**

**Step 5)** Put the SD card into the SD Card slot in your Wii U.

**Step 6)** Turn on your Wii U, and get to the [Homebrew Launcher](https://github.com/FlimFlam69/WiiUTutorial/wiki/2:-Preparing-&-Running-the-Kernel-Exploit) using your preferred method. (If you've been following the guide up until this point, you should be able to use Haxchi to get to the Homebrew Launcher.)

**Step 7)** Run the Haxchi Installer

**Step 8)** Select the DS virtual console game that you're using (for Haxchi) and install Haxchi. After this is complete, it will bring you back into the system menu.

If successful, you'll eventually come to a black screen. It will ask you to confirm if you would like to format your SD card and dump your NAND (which is why I had you backup your SD card earlier). Tap the '**power**' button on your Wii U (*not the tablet*). It will begin to format and dump the NAND. Have patience, as this can take a while depending on what is installed onto the internal memory (this is a one time procedure). When it's done, it'll bring you to the system menu. But this time, it's running off of your SD card! Copy the contents back to your SD card from your computer and you're good to go!

* **NOTE:** Holding '**A**' while the Haxchi title is booting up will now bring you to the homebrew launcher.

&nbsp;

## Running redNAND from Homebrew Launcher

If you prefer to keep Haxchi as a way to boot the Homebrew Launcher, than you can still boot redNAND from that.

**Step 1)** Make sure your '[fw.img](https://drive.google.com/open?id=0BzJAGHWBJ_5sejkycGdDemQtc3M)' is on the root of your SD card.

**Step 2)** Download the latest [CFW Booter.](http://wiiubru.com/appstore/zips/cfwbooter.zip)

* **NOTE:** If you have taken the time to setup your SD card as instructed by the [starter pack setup guide](https://github.com/FlimFlam69/WiiUTutorial/wiki/0:-Starter-Pack), then you can skip to **Step 4**

**Step 3)** Set things up in the SD card like this:

* SD:/wiiu/apps/cfwbooter/cfwboot.elf
* SD:/wiiu/apps/cfwbooter/icon.png
* SD:/wiiu/apps/cfwbooter/meta.xml

**Step 4)** Put the SD card into the SD Card slot in your Wii U.

**Step 5)** Get into the homebrew launcher with your [preferred method.](https://github.com/FlimFlam69/WiiUTutorial/wiki/2:-Preparing-&-Running-the-Kernel-Exploit) (Haxchi is a valid way to do this)

**Step 6)** Run 'CFW Booter' from the Homebrew Launcher.

And it'll boot you right into redNAND!

&nbsp;

## *Back to [Table of Contents](https://github.com/FlimFlam69/WiiUTutorial/wiki)*
## *Continue to [Brazilian Title Install Method](https://github.com/FlimFlam69/WiiUTutorial/wiki/6:-Brazilian-Title-Install-Method)*