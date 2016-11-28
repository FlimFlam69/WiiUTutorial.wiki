Now that we can get into the Homebrew Launcher, lets install Haxchi to the System Menu so we don't need any wireless connections anymore to run hacks or homebrew.

* *This is written with the assumption that you are running Windows.*
* *This is written with the assumption that you have set up your SD card as instructed by the [Preparing & Running the Kernel Exploit](https://github.com/FlimFlam69/WiiUTutorial/wiki/2:-Preparing-&-Running-the-Kernel-Exploit) section. I specifically want the Homebrew Launcher in the correct spot on your SD card*
* If you've come looking for information on redNAND, you should read up on it [here.](https://gbatemp.net/threads/how-to-setup-rednand-w-sigpatches.446818/)

## Installing Haxchi

Let's use Haxchi to install and launch Homebrew from the System Menu!

* Again, kudos to FIX94 for working on smea's haxchi stuff!

**Step 1)** From the eShop, you will need to *legitamately* own and install one of the following DS virtual console games:

| Compatible Haxchi Games        |
| ------------- |
| Big Brain Training      
| Brain Age/ Brain Training|
| DK: Jungle Climber |
| Kirby: Canvas Curse     |
| Kirby: Mass Attack|
| Kirby: Squeak Squad /Kirby: Mouse Attack|
| Legend of Zelda: Phantom Hourglass, The |
| Legend of Zelda: Spirit Tracks, The |
| Mario & Luigi: Partners in Time |
| Mario Kart DS |
| New Super Mario Bros. |
| Starfox Command |
|  Super Mario 64 DS |
|  Wario: Master of Disguise |
|  WarioWare: Touched |
|  Yoshi's Island DS |
|  Yoshi's Touch & Go |

* **NOTE:** Currently, Brain Age is the cheapest ($6.99) on the eShop. If you already own one of these games, you can proceed. We will be replacing files in the VC game you choose to use, so they will be rendered unplayable. If you wish to play the game again you can delete it and then redownload it from the eShop - though that will completely dismantle the work we accomplish in this section. 

* **NOTE 2:** In order for this to work, the game **MUST** be on the Wii U internal storage. After we're done creating Haxchi, you can move it to your USB device if you choose to do so.

* **NOTE 3:** If you don't already own one of these games, you need to remove any kind of update-blocking precautions you may be using.

**Step 2)** You need to download the latest releases of 'haxchi.elf' and 'haxchi.zip' [here.](https://github.com/FIX94/haxchi/releases)

**Step 3)** Make a folder in the following directory on your SD card:

* SD:\wiiu\apps

Name it 'haxchi_installer' or whatever you want it to be called. Put the 'haxchi.elf' you downloaded in the last step in this new folder you just made. Now your SD card should look like this: 

* SD:\wiiu\apps\haxchi_installer\haxchi.elf

**Step 4)** Unzip the contents of the 'haxchi.zip' into the root directory of your SD card.

* SD:\haxchi

**Step 5)** Put the SD card into the SD Card slot in your Wii U

**Step 6)** Turn on your Wii U, and get to the Homebrew Launcher using your preferred method, and launch the 'haxchi.elf'

**Step 7)** A black screen will appear with the name of the app, and credits on the top. It will automatically detect compatible Haxchi titles installed on your Wii U's internal storage. Select the game and press '**A**'.

**Step 8)** It will give you a message that reads:

> This will install Haxchi. To remove it you have to delete and re-install the game. If you are sure press A, else press HOME.

Press 'A' to install Haxchi.

This will proceed to install Haxchi, and it will then reboot to the system menu. If it worked, you should be seeing the Haxchi icon instead of the chosen DS virtual console game! 

&nbsp;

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

## Installing Haxchi

Now that we got all that stuff out of the way, let's use Haxchi to install and launch Homebrew from the System Menu!

* Again, kudos to FIX94 for working on smea's haxchi stuff!

**Step 1)** From the eShop, you will need to *legitamately* own and install one of the following DS virtual console games:

| Compatible Haxchi Games        |
| ------------- |
| Big Brain Training      
| Brain Age/ Brain Training|
| DK: Jungle Climber |
| Kirby: Canvas Curse     |
| Kirby: Mass Attack|
| Kirby: Squeak Squad /Kirby: Mouse Attack|
| Legend of Zelda: Phantom Hourglass, The |
| Legend of Zelda: Spirit Tracks, The |
| Mario & Luigi: Partners in Time |
| Mario Kart DS |
| New Super Mario Bros. |
| Starfox Command |
|  Super Mario 64 DS |
|  Wario: Master of Disguise |
|  WarioWare: Touched |
|  Yoshi's Island DS |
|  Yoshi's Touch & Go |

* **NOTE:** Currently, Brain Age is the cheapest ($6.99) on the eShop. If you already own one of these games, you can proceed. We will be replacing files in the VC game you choose to use, so they will be rendered unplayable. If you wish to play the game again you can delete it and then redownload it from the eShop - though that will completely dismantle the work we accomplish in this section. 

* **NOTE 2:** You can install the game to the internal storage, or to a USB HDD. In any case, know where the DS VC game was installed to.

* **NOTE 3:** If you don't already own one of these games, you need to take off Chncdcksn hax in order to install one. Set your connection to Auto-obtain DNS, access the eShop to buy one of these titles, wait until it has finished installing, and then reapply [Chncdcksn hax.](https://github.com/FlimFlam69/WiiUTutorial/wiki/1:-Blocking-Updates-From-Nintendo#chncdcksn-hax)

**Step 2)** Turn on your Wii U, get to the Homebrew Launcher using your preferred method, and launch CFW Booter.

* **NOTE:** I'm assuming you've read and followed the last three sections up to this point.

**Step 3)** Now that IOSUhax is on and running, this means wupserver is running in the background. Hop back over to your computer. 

**Step 4)** Download & extract the latest version of vickdu31's [Haxchi_Installer.](https://github.com/vickdu31/Haxchi_Installer/releases) 

* **NOTE:** Thank you [vickdu31](https://github.com/vickdu31) for this awesome tool! 

**Step 5)** Open 'haxchi_installer_v1.2.py' (or whatever the current release is named).

**Step 6)** Follow the on screen prompts. 

* **NOTE:** It will ask you questions like, "What is your console region", "What NDS game do you want to hack", and "where is your game located". Answer everything as accurately as possible.

**Step 7)** It'll ask you "Which icon do you want to use for... ?". This will actually be changing the look of the chosen haxchi title, so it doesn't look like a DS virtual console game. This question is purely for aesthetic purposes, so choose which ever one you want.

**Step 8)** It'll ask you if you want to edit the game name. For example, instead of the Haxhi title be identified as 'Mario Kart DS' on the system menu, we can change that to, 'Homebrew Loader' or 'Custom Firmware'. Again, this is optional and you do not have to change this.

**Step 9)** It'll ask you, "Do you want to use the Wii Homebrew Channel Boot Sound?". If you say yes, it will change the boot sound of the chosen Haxchi title. Once again, you do not have to change this if you don't want to.

**Step 10)** It'll ask you if you have your Wii U IP address. After confirming that you do, type in your Wii U's IP address (the address I told you to write down at the end of the last section).

**Step 11)** It'll ask, "Would you like to use current config.txt?" The 'config.txt' sets the default app Haxchi will boot into on the SD card, and what it will boot into if a certain button is held. It doesn't say immediately, but the 'config.txt' is set to boot into the Homebrew Launcher by default. If the presented setup looks okay with you, then you can continue. 

* **NOTE:** If you want to change the configuration, type '**n**' then '**enter**' to make the actual 'config.txt' open up. Here you can set paths to whatever you want on the SD card. If you want to make something boot into the compiled 'fw.img' (IOSUhax) do not set it to boot the 'CFW booter'. Instead, point the path to the fw.img. When you're done here, hit 'file', then 'save'. Get back to the 'Haxchi_Installer' and press **'enter'** to continue

**Step 12)** It'll present everything you chose to set. If you're okay, you can proceed.

**Step 13)** It'll confirm that it has connected to the Wii U. You can press **'enter'** to proceed.

**Step 14)** It may take a little bit to transfer everything depending on what you chose to do, but the prompt will let you know when it's done. When it is, close the 'Haxchi_Installer' and restart the Wii U.

When you see your system menu again, your haxchi title should be ready to go! If you changed the icon, you'll notice it immediately.

* **NOTE:** If something went wrong and you want to start from the beginning, just delete the chosen DS virtual console game and redownload it from the eShop. This will restore the game to it's original state before anything was modified.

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

&nbsp;

## *Back to [Table of Contents](https://github.com/FlimFlam69/WiiUTutorial/wiki)*
## *Continue to [Brazillian Title Install Method](https://github.com/FlimFlam69/WiiUTutorial/wiki/4:-Brazillian-Title-Install-Method)*