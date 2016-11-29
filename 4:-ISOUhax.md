* *This is written with the assumption that you are running Windows.*

## Choosing CFW or redNAND

~**Under Construction**~~

So now that we have installed Haxchi, it's now much easier to boot whatever homebrew we want. For some people, just having the homebrew launcher accessible through the system menu is enough, but you're here because you want to go a bit deeper down this rabbit hole. Instead of the homebrew channel, let's boot IOSUhax!

IOSUhax let's us do a lot of things. For advanced users, this is a great tool to peek and poke at the inner file system of the Wii U. For everyone else, this helps us play games! After we're done here, we'll be able to install/ play games from out of our region, install eShop exclusive games, install virtual console titles, and install DLC that were not previously downloaded/ purchased from Nintendo's online store.

So let's get down to it. We can either go one of two ways with this: 

### [Custom Firmware (CFW)](https://drive.google.com/open?id=0BzJAGHWBJ_5sVnpHSno4VVJnb2s)
This will patch the system menu so we can do all sorts of cool stuff. More specifically - this will patch signature checks, meaning we can run whatever we want without having genuine permissions. 

### [redNAND](https://drive.google.com/open?id=0BzJAGHWBJ_5sejkycGdDemQtc3M)
redNAND is short for 'Redirected NAND'. Simply put, it's your system menu running on your SD card instead of internally in the Wii U - with all the same features as CFW. This means if you install something bad or screw up royally, it's okay! Your Wii U isn't a brick, you just screwed up the files on the SD card.
* For 8gb Wii U models, this requires a 16gb SD card
* For 32gb Wii U models, this requires a 64gb SD card

Above, I've linked you to pre-compiled images for both CFW and redNAND. Choose which one you'd like to go with and keep reading! (If you would like to compile an image yourself, I've included instructions on how to do that below.)

&nbsp;

## Modifying Haxchi

In the last section, we installed Haxchi and it was configured by default to load the Homebrew Launcher. We're going to change that to load into either CFW or redNAND (whatever you chose).

* *I'm writing this assuming that you have already installed Haxchi and still have the tools that were used.*

**Step 1)** Put the fw.img you just downloaded into the root of your SD card.

* SD:\fw.img

**Step 2)** Download my modified [config.txt](https://drive.google.com/open?id=0BzJAGHWBJ_5sRlhjMG41QVhqTEE)

**Step 3)** Replace the 'config.txt' located in the 'haxchi' folder on the root of the SD card with the one you just downloaded.

* **NOTE:** (redNAND users only) Backup all of the contents of your SD card to your computer **now.**

**Step 4)** Put the SD card into the SD Card slot in your Wii U.

**Step 5)** Run Haxchi to get into the Homebrew Launcher.

**Step 6)** Run the Haxchi Installer

**Step 7)** Select the DS virtual console game that you're using (for Haxchi) and install Haxchi. After this is complete, it will bring you back into the system menu.

* **For CFW users:** If successful, you won't be booting into the homebrew launcher anymore. You should see a White screen that says 'Wii U' as if it's loading something. On the tablet, you'll briefly see an image flash that says 'IOSUhax'. It will proceed to launch the system menu. Congratulations, you've launched CFW!

* **For redNAND users:** If successful, you'll eventually come to a black screen. It will ask you to confirm if you would like to format your SD card and dump your NAND (which is why I had you backup your SD card earlier). Tap the '**power**' button on your Wii U (*not the tablet*). It will begin to format and dump the NAND. Have patience, as this can take a while depending on what is installed onto the internal memory. When it's done, it'll bring you to the system menu. But this time, it's running off of your SD card! Copy the contents back to your SD card from your computer and you're good to go!

 

## Compiling IOSUhax

Right off the bat, I want to let everyone know that I am basically retelling [FIX94's guide on building IOSUhax](http://gbatemp.net/threads/building-iosuhax-on-windows.447023/). Not only has he done so much for the scene, he has also done a very good job at explaining how to compile IOSUhax. If you would like to go check out his guide, I've already linked you to the original thread two sentences ago. If you like the format I've been writing this guide in, keep reading!

**Step 1)** [Download & Install Python 2.7.](https://www.python.org/ftp/python/2.7.12/python-2.7.12.msi) Before installation, you will see a window with the text, "Customize Python 2". In that window you'll see a scrollable box. Navigate to the very bottom until you see a box that says '**Add python.exe to PATH**'. Make sure that checkbox is clicked/ checked, and you can proceed with the installation.

* **NOTE:** This process (in particular) will work with [Python 3.5](https://www.python.org/ftp/python/3.5.2/python-3.5.2.exe) as well if you already have that installed. You just need to find and enable the '**Add Python 3.5 to PATH**' function if you didn't do that.

**Step 2)** Open a command prompt. 
* You can do this by using the Windows + R shortcut for 'Run'. A textbox should appear, type 'cmd' and hit enter.
* You can also hit the 'Start' button in Windows and find 'Run' that way. A textbox should appear, type 'cmd' and hit enter.

**Step 3)** If you installed Python 2.7 from the provided link from **Step 1**, copy and paste the following into the command prompt using the CTRL+C and CTRL+V commands.

> pip install --use-wheel --no-index --find-links=https://bitbucket.org/alexandrul/wheels/downloads/pycrypto-2.6.1-cp27-none-win32.whl pycrypto

This will install pycrypto automatically to your computer. You can close the command prompt now.

**Step 4)** [Download the devkitpro updater.](https://sourceforge.net/projects/devkitpro/files/latest/download) When you initiate the install, you'll come to a window that gives you a bunch of options of what to install. You can uncheck everything *except* for **Minimal System** and **devkitARM**. After that, proceed with the installation until it's finished.

**Step 5)** [Download FIX94's pre-compiled armips.](https://mega.nz/#!Mw5UVTTB!8DFGcSAj5APcYy6nJrwXdLiDITTCJT8xKXAqepXEU-w) Place 'armips.exe' in the following directory:

* C:\devkitPro\msys\bin

**Step 6)** [Download dimok's fork of IOSUhax.](https://github.com/dimok789/iosuhax) (Click on 'Clone or Download' and then click 'Download ZIP') Extract the contents of this zip into an empty directory, but make sure the directory's name does not contain any empty spaces. For example:

* 'C:\my folder\iosuhax' is **INCORRECT**
* 'C:\my_folder\iosuhax' is **CORRECT**

**Step 7)** In the directory you just unzipped IOSUhax to, go into the 'bin' folder. Right-click the 'getfwimg.py' file and under the new 'Edit with IDLE' option, click 'Edit with IDLE'.

**Step 8)** Towards the top of the editable notepad-like window that pops up, you will see (on lines 5 and 6 from the top) this:
>wiiu_common_key = "you have to insert this yourself"

>starbuck_ancast_key = "you have to insert this yourself"

Within those parenthesis, enter in the Wii U Common Key and Starbuck Ancast Key. When you're done, click on 'File', then 'Save'. You can now exit this window.

* **NOTE:** Sharing/ Linking to these keys on /r/WiiUHacks will result in a ban, no exceptions. You can find these keys with a simple Google search.  

**Step 9)** Get to the root directory of the folder you extracted IOSUhax to. Hold the 'Shift' key and right-click somewhere in empty space of the folder. Select, 'Open command Window Here'. A command prompt will pop up.

**Step 10)** Type 'make cfw' into the command prompt. This will give you a compiled 'fw.img' in the root directory.

* **NOTE:** Use the command 'make' to compile a version for redNAND. If you don't know what that is, ignore this note. If you want a more in depth guide on redNAND, you can [check this guide out here](https://gbatemp.net/threads/how-to-setup-rednand-w-sigpatches.446818/) by iAqua of GBATemp.

And with that, you have successfully compiled your own IOSUhax. Let's move on and use it!

* **NOTE:** To be clear, this guide is written with the assumption that you *did not* compile the redNAND version of IOSUhax. Again, if you don't know what I'm talking about - please ignore this note.

&nbsp;

## Running IOSUhax

**Step 1)** In the last section, we compiled a file called 'fw.img'. Put this file onto the root of your SD card.

**Step 2)** Download the latest [CFW Booter.](http://wiiubru.com/appstore/zips/cfwbooter.zip)

**Step 3)** Set things up in the SD card like this:

* SD:/wiiu/apps/cfwbooter/cfwboot.elf
* SD:/wiiu/apps/cfwbooter/icon.png
* SD:/wiiu/apps/cfwbooter/meta.xml

**Step 4)** Put the SD card into the SD Card slot in your Wii U.

**Step 5)** Get into the homebrew launcher with your [preferred method.](https://github.com/FlimFlam69/WiiUTutorial/wiki/2:-Preparing-&-Running-the-Kernel-Exploit)

**Step 6)** Run 'CFW Booter' from the Homebrew Launcher.

If all goes well, you should be seeing a screen that says 'IOSUHAX' - but ultimately you will be brought back to the system menu. Congratulations, you are now running dimok's branch of IOSUhax! Now that we know the 'fw.img' works, we know that something called 'wupserver' is running in the background on your Wii U. This allows us to modify stuff on the Wii U over a network, so we'll get back to this later.

&nbsp;

## Finding your Wii U's IP address

Now that we know the compiled 'fw.img' works, we need to find the IP address of the Wii U before we can move onto to anything Haxchi related. *Make sure your Wii U and the PC your working on are connected to the same network.*

**Step 1)** Download the latest [ftpiiu](https://github.com/dimok789/ftpiiu/releases)

**Step 2)** Set things up in the SD card like this:

* SD:/wiiu/apps/ftpiiu/ftpiiu.elf
* SD:/wiiu/apps/ftpiiu/icon.png
* SD:/wiiu/apps/ftpiiu/meta.xml

**Step 3)** Put the SD card into the SD Card slot in your Wii U.

**Step 4)** Get into the homebrew launcher with your [preferred method.](https://github.com/FlimFlam69/WiiUTutorial/wiki/2:-Preparing-&-Running-the-Kernel-Exploit)

**Step 5)** Run 'ftpiiu' from the Homebrew Launcher.

**Step 6)** A black screen will appear, and on the bottom left hand corner you should be seeing the IP address. It should look something like this: **192.168.XXX.XXX** (These Xs represent whatever numbers appear on your screen.) Write this number down somewhere, you will need it in the next section.

&nbsp;

## Installing/ Uninstalling Regionhax [Optional]

Regionhax is a mod we can perform in order to make our Wii U console region free. If you plan on regularly using the IOSUhax we compiled earlier, then you already will be able to run any game from any region. For people who would rather have the Wii U region free in sysNAND (without IOSUhax) then keep reading!

* **NOTE:** For those who have installed regionhax in the past and wish to uninstall it in favor of using IOSUhax, I have included instructions on how to uninstall Regionhax as well.

* **NOTE 2:** As of right now, having regionhax installed while also running IOSUhax will not conflict in any way.

----------------------------------------------------------------------------------------------------------------------

**BRICK WARNING:** Although simple, this is somewhat of a dangerous procedure. We will be editing a very important file, and if you answer the questions in the installer/ uninstaller incorrectly, you can absolutely end up bricking your Wii U.

**I am not responsible for any bricks that you may cause.**

----------------------------------------------------------------------------------------------------------------------

### **Installing Regionhax** 

**Step 1)** Turn on your Wii U, get to the Homebrew Launcher using your preferred method, and launch CFW Booter. When the system menu pops up, hop onto the computer you're working on.

**Step 2)** Download and extract vickdu31's [Regionhax Installer](https://drive.google.com/open?id=0BzJAGHWBJ_5sZmthZXRxWFFUOUk)

**Step 3)** Run 'regionhax_installer_v1.0.py'

* **NOTE:** This requires Python 2.7 to be installed.

**Step 4)** Follow the prompts and answer each question as accurately as possible. You will not be asked anything complicated.

**Step 5)** It will ask you for your Wii U's IP address. Enter this information in and proceed.

* **NOTE:** If you don't have that information, then you need to review [this section.](https://github.com/FlimFlam69/WiiUTutorial/wiki/3:-IOSUhax-and-Haxchi#finding-your-wii-us-ip-address)

**Step 6)** It will then proceed and attempt to connect to your Wii U. Once it does, it will let you know. Press **'enter'** to proceed.

**Step 7)** It will let you know when it has completed installing Regionhax. Close the 'Regionhax Installer' and restart your Wii U.

If your Wii U boots up, congratulations! You've successfully made your Wii U region free and didn't brick it in the process.

### **Uninstalling Regionhax** 

**Step 1)** Turn on your Wii U, get to the Homebrew Launcher using your preferred method, and launch CFW Booter. When the system menu pops up, hop onto the computer you're working on.

**Step 2)** Download and extract vickdu31's [Regionhax Uninstaller](https://drive.google.com/open?id=0BzJAGHWBJ_5sb2tiVHVwY1JXc28)

**Step 3)** Run 'regionhax_uinstaller_v1.0.py'

* **NOTE:** This requires Python 2.7 to be installed.

**Step 4)** Follow the prompts and answer each question as accurately as possible. You will not be asked anything complicated.

**Step 5)** It will ask you for your Wii U's IP address. Enter this information in and proceed.

* **NOTE:** If you don't have that information, then you need to review [this section.](https://github.com/FlimFlam69/WiiUTutorial/wiki/3:-IOSUhax-and-Haxchi#finding-your-wii-us-ip-address)

**Step 6)** It will then proceed and attempt to connect to your Wii U. Once it does, it will let you know. Press **'enter'** to proceed.

**Step 7)** It will let you know when it has completed uninstalling Regionhax. Close the 'Regionhax Uninstaller' and restart your Wii U.

If your Wii U boots up, congratulations! You've successfully uninstalled Regionhax and didn't brick the Wii U in the process.
