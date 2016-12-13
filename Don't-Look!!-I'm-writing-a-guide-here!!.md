**~Under Construction~**

## Mocha CFW

So now that we have installed Haxchi, it's now much easier to boot whatever homebrew we want. For some people, just having the homebrew launcher accessible through the system menu is enough, but you're here because you want to go a bit deeper down this rabbit hole. Instead of the homebrew channel, let's boot IOSUhax!

**Mocha CFW** let's us do a lot of things. For advanced users, this is a great tool to peek and poke at the inner file system of the Wii U. For everyone else, this helps us play games! After we're done here, we'll be able to install/ play games from out of our region, install eShop exclusive games, install virtual console titles, and install DLC that were not previously downloaded/ purchased from Nintendo's online store.

So let's get down to it. We can either go one of two ways with this: 

### [Mocha CFW](https://github.com/FlimFlam69/WiiUTutorial/wiki/Don't-Look!!-I'm-writing-a-guide-here!!#haxchi-for-mocha-cfw)

CFW is short for **Custom Firmware**. Running this function in Mocha uses IOSUhax to patch the system menu (sysNAND) so we can do all sorts of cool stuff. More specifically - this will patch signature checks, meaning we can run whatever we want without having genuine permissions. Games that don't match your Wii U's region will also run!

### [Mocha CFW with redNAND](https://github.com/FlimFlam69/WiiUTutorial/wiki/Don't-Look!!-I'm-writing-a-guide-here!!#haxchi-for-mocha-cfw-with-rednand)
redNAND is short for 'Redirected NAND'. Simply put, it's your system menu running on your SD card instead of internally in the Wii U - with all the same features as the custom firmware function. This means if you install something bad or screw up badly, it's okay! Your Wii U isn't a brick, you just screwed up the files on the SD card.
* For 8gb Wii U models, this requires a 16gb+ SD card
* For 32gb Wii U models, this requires a 64gb+ SD card


* **NOTE:** vWii **will not work** if you try to access it from redNAND. Also, vWii virtual console games **will not work** on redNAND. However, you can access vWii and play vWii virtual console games when using the Custom Firmware function of Mocha CFW.

--------------------------------------------------------------------------

**Odds are low, but you can potentially brick your Wii U by attempting to use redNAND. Proceed with caution. I am not responsible for any bricks that you may cause.**

--------------------------------------------------------------------------

&nbsp;

## Modifying Haxchi

In the [last section](https://github.com/FlimFlam69/WiiUTutorial/wiki/3:-Installing-Haxchi), we installed Haxchi and it was configured by default to load the Homebrew Launcher. We're going to change that to load into **Mocha CFW** of **Mocha CFW with redNAND** (whatever you chose).

* *I'm writing this assuming that you have already installed Haxchi and still have the tools that were used. If not, take the time to set up your SD card with the Haxchi Installer as instructed by the [starter pack setup guide](https://github.com/FlimFlam69/WiiUTutorial/wiki/0:-Starter-Pack).*

&nbsp;

### Haxchi for Mocha CFW

* **NOTE:** If you have taken the time to setup your SD card as instructed by the [starter pack setup guide](https://github.com/FlimFlam69/WiiUTutorial/wiki/0:-Starter-Pack), then you can skip to **Step 2**

**Step 1)** Download the latest release of [**Mocha CFW**](http://wiiubru.com/appstore/zips/mocha.zip). Extract the '**apps**' folder into the '**wiiu**' folder.

**Step 2)** Download my modified [config.txt](https://drive.google.com/open?id=0BzJAGHWBJ_5sYzNFXy1nWFR1bU0)

**Step 3)** Replace the 'config.txt' located in the 'haxchi' folder on the root of the SD card with the one you just downloaded.

**Step 4)** Put the SD card into the SD Card slot in your Wii U.

**Step 5)** Turn on your Wii U, and get to the [Homebrew Launcher](https://github.com/FlimFlam69/WiiUTutorial/wiki/2:-Preparing-&-Running-the-Kernel-Exploit) using your preferred method. 

* **NOTE:** If you've been following the guide up until this point, you should be able to use Haxchi to get to the Homebrew Launcher.

**Step 6)** Run the Haxchi Installer

**Step 7)** Select the DS virtual console game that you're using (for Haxchi) and install Haxchi. After this is complete, it will bring you back into the system menu.

**Step 8)** Select/ Run your Haxchi title to boot into **Mocha CFW.** 

**Step 9)** The Mocha CFW menu should pop up. Use the **d-pad** to cycle through options, and make sure everything is set to this:

* Config view mode: **default**
* Skip the menu on launch: **on**
* Show launch image: **off**
* redNAND: **off**  

**Step 10)** Press '**A**' to confirm and exit.

If successful, it will proceed to launch the system menu. Congratulations, you've successfully launched Mocha CFW!

* **NOTE:** Holding '**A**' while the Haxchi title is booting will now bring you to the homebrew launcher.

* **NOTE:** Holding '**B**' while the Haxchi title is booting will bring up the Mocha CFW configuration menu.


&nbsp;

### Haxchi for Mocha CFW with redNAND

* **NOTE:** If you have taken the time to setup your SD card as instructed by the [starter pack setup guide](https://github.com/FlimFlam69/WiiUTutorial/wiki/0:-Starter-Pack), then you can skip to **Step 2**

**Step 1)** Download the latest release of [**Mocha CFW**](http://wiiubru.com/appstore/zips/mocha.zip). Extract the '**apps**' folder into the '**wiiu**' folder.

**Step 2)** Download my modified [config.txt](https://drive.google.com/open?id=0BzJAGHWBJ_5sYzNFXy1nWFR1bU0)

**Step 3)** Replace the 'config.txt' located in the 'haxchi' folder on the root of the SD card with the one you just downloaded.

**Step 4)** Backup everything on your SD card to our PC.

**Step 5)** Put the SD card into the SD Card slot in your Wii U.

**Step 6)** Turn on your Wii U, and get to the [Homebrew Launcher](https://github.com/FlimFlam69/WiiUTutorial/wiki/2:-Preparing-&-Running-the-Kernel-Exploit) using your preferred method. 

* **NOTE:** If you've been following the guide up until this point, you should be able to use Haxchi to get to the Homebrew Launcher.

**Step 7)** Run the Haxchi Installer

**Step 8)** Select the DS virtual console game that you're using (for Haxchi) and install Haxchi. After this is complete, it will bring you back into the system menu.

**Step 9)** Select/ Run your Haxchi title to boot into **Mocha CFW.** 

**Step 10)** The Mocha CFW menu should pop up. Use the **d-pad** to cycle through options, and make sure everything is set to this:

* Config view mode: **expert**
* Skip the menu on launch: **on**
* Show launch image: **off**
* redNAND: **on**  
* SEEPROM redirection: **on**
* OTP redirection: **on**
* Use syshax.xml (coldboothax): **off**

**Step 11)** Press '**A**' to confirm and exit.

**Step 12)** The following black screen that appears is the redNAND setup. Press the power button **on the console** to confirm that you would like to dump your NAND.

* **NOTE:** Depending on what is installed on your console already, this process may take a while.

**Step 13)** Your Wii U may end up on a black screen. This is normal, as the SD card has been reformatted. Put the SD card back into your PC, and restore the SD card with the backup you made in **Step 4**.

**Step 14)** Put the SD card into the SD Card slot in your Wii U.

**Step 15)** Boot your Wii U up. Make a folder called '**sysNAND**' on the system menu.

**Step 16)** Launch the Haxchi title.

If you don't see the '**sysNAND**' folder you just made in **Step 15**, congratulations! You've successfully booted Mocha CFW in redNAND.

* **NOTE:** Holding '**A**' while the Haxchi title is booting will now bring you to the homebrew launcher.

* **NOTE:** Holding '**B**' while the Haxchi title is booting will bring up the Mocha CFW configuration menu.







----------------------------------------------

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