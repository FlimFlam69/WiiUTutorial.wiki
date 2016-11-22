Now let's get our hands a little dirtier! Now that we can get into the Homebrew Launcher, lets install it to the System Menu so we don't need any wireless connections anymore to run hacks or homebrew.

* *This is written with the assumption that you are running Windows.*
* *This is written with the assumption that you have set up your SD card as instructed by the [Preparing & Running the Kernel Exploit](https://github.com/FlimFlam69/WiiUTutorial/wiki/2:-Preparing-&-Running-the-Kernel-Exploit) section. I specifically want the Homebrew Launcher in the correct spot on your SD card*

## Compiling IOSUhax

Right off the bat, I want to let everyone know that I am basically retelling [FIX94's guide on building IOSUhax](http://gbatemp.net/threads/building-iosuhax-on-windows.447023/). Not only has he done so much for the scene, he has also done a very good job at explaining how to compile IOSUhax. If you would like to go check out his guide, I've already linked you to the original thread two sentences ago. If you like the format I've been writing this guide in, keep reading!

**Step 1)** [Download & Install Python 2.7.](https://www.python.org/ftp/python/2.7.12/python-2.7.12.msi) Before installation, you will see a window with the text, "Customize Python 2". In that window you'll see a scrollable box. Navigate to the very bottom until you see a box that says '**Add python.exe to PATH**'. Make sure that checkbox is clicked/ checked, and you can proceed with the installation.

* **NOTE:** This process (in particular) will work with [Python 3.5.](https://www.python.org/ftp/python/3.5.2/python-3.5.2.exe) as well if you already have that installed. You just need to find and enable the '**Add Python 3.5 to PATH**' function if you didn't do that.

**Step 2)** Open a command prompt. 
* You can do this by using the Windows + R shortcut for 'Run'. A textbox should appear, type 'cmd' and hit enter.
* You can also hit the 'Start' button in Windows and find 'Run' that way. A textbox should appear, type 'cmd' and hit enter.

**Step 3)** If you installed Python from the provided link from **Step 1**, copy and paste the following into the command prompt using the CTRL+C and CTRL+V commands.

* Python 2.7

> pip install --use-wheel --no-index --find-links=https://bitbucket.org/alexandrul/wheels/downloads/pycrypto-2.6.1-cp27-none-win32.whl pycrypto

* Python 3.5 (just in case)

>pip install --use-wheel --no-index --find-links=https://github.com/sfbahr/PyCrypto-Wheels/raw/master/pycrypto-2.6.1-cp35-none-win32.whl pycrypto

This will install pycrypto automatically to your computer. You can close the command prompt now.

**Step 4)** [Download the devkitpro updater.](https://sourceforge.net/projects/devkitpro/files/latest/download) When you initiate the install, you'll come to a window that gives you a bunch of options of what to install. You can uncheck everything *except* for **Minimal System** and **devkitARM**. After that, proceed with the installation until it's finished.

**Step 5)** [Download FIX94's pre-compiled armips.](https://mega.nz/#!Mw5UVTTB!8DFGcSAj5APcYy6nJrwXdLiDITTCJT8xKXAqepXEU-w) Place 'armips.exe' in the following directory:

* C:\devkitPro\msys\bin

**Step 6)** [Download dimok's fork of IOSUhax.](https://github.com/dimok789/iosuhax/archive/master.zip) Extract the contents of this zip into an empty directory, but make sure the directory's name does not contain any empty spaces. For example:

* 'C:\my folder\iosuhax' is **INCORRECT**
* 'C:\my_folder\iosuhax' is **CORRECT**

**Step 7)** In the directory you just unzipped IOSUhax to, go into the 'bin' folder. Right-click the 'getfwimg.py' file and under the new 'Edit with IDLE' option, click 'Edit with IDLE'.

**Step 8)** Towards the top of the editable notepad-like window that pops up, you will see this:

>wiiu_common_key = "you have to insert this yourself"

>starbuck_ancast_key = "you have to insert this yourself"

Within those parenthesis, enter in the Wii U Common Key and Starbuck Ancast Key. When you're done, click on 'File', then 'Save'. You can now exit this window.

* **NOTE:** Sharing/ Linking to these keys on /r/WiiUHacks will result in a ban, no exceptions. You can find these keys with a simple Google search.  

**Step 9)** Get to the root directory of the folder you extracted IOSUhax to. Hold the 'Shift' key and right-click somewhere in empty space of the folder. Select, 'Open command Window Here'. A command prompt will pop up.

**Step 10)** Type 'make cfw' into the command prompt. This will give you a compiled 'fw.img' in the root directory.

* **NOTE:** Use the command 'make rednand' to make a version for redNAND. If you don't know what that is, ignore this note. If you want a more in depth guide on redNAND, you can [check this guide out here](https://gbatemp.net/threads/how-to-setup-rednand-w-sigpatches.446818/) by iAqua of GBATemp.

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

If all goes well, you should be seeing a screen that says 'IOSUHAX' - but ultimately you will be brought back to the system menu. Congratulations, you are now running dimok's branch of IOSUhax! Now that we know the 'fw.img' works, we know that something called 'wupserver' is running in the background on your Wii U. This allows us to modify stuff on the Wii U over a network, so you can imagine this is dangerous if you don't know what you're doing... but we'll get back to this later.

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

## Using Haxchi

Now that we got all that stuff out of the way, let's use Haxchi to install the Homebrew Launcher from the System Menu!

* Again, kudos to FIX94 for working on smea's haxchi stuff!

**Step 1)** From the eShop, you will need to *legitamately* own and install one of the following DS virtual console games:

> Brain Age/ Brain Training

> Kirby: Squeak Squad /Kirby: Mouse Attack

> Legend of Zelda: Phantom Hourglass, The

> Mario Kart DS

> New Super Mario Bros.

> Starfox Command

> Super Mario 64 DS

> WarioWare: Touched

> Yoshi's Island DS

> Yoshi's Touch & Go

* **NOTE:** Currently, Brain Age is the cheapest ($6.99) on the eShop. If you already own one of these games, you can proceed. We will be replacing files in the VC game you choose to use, so they will be rendered unplayable. If you wish to play the game again you can delete it and then redownload it from the eShop - though that will completely dismantle the work we accomplish in this section. 

* **NOTE 2:** You can install the game to the internal storage, or to a USB HDD. In any case, know where the DS VC game was installed to.

* **NOTE 3:** If you don't already own one of these games, you need to take off Chncdcksn hax in order to install one. Set your connection to Auto-obtain DNS, access the eShop to buy one of these titles, wait until it has finished installing, and then reapply [Chncdcksn hax.](https://github.com/FlimFlam69/WiiUTutorial/wiki/1:-Blocking-Updates-From-Nintendo#chncdcksn-hax)

**Step 2)** Turn on your Wii U, get to the Homebrew Launcher using your preferred method, and launch CFW Booter.

* **NOTE:** I'm assuming you've read and followed the last three sections up to this point.

**Step 3)** Now that IOSUhax is on and running, this means wupserver is running in the background. Hop back over to your computer. 

**Step 4)** Go to the IOSUhax folder, where you compiled 'fw.img' in the first section. Go into the wupserver folder.

**Step 5)** Right-click the 'wupclient.py' file and under the 'Edit with IDLE' option, click 'Edit with IDLE'.

**Step 6)** An editable notepad-like window will pop up. On line 29, you will see an IP address. Replace this address with the one you found in the last section. (The one I told you to write down.)

* **NOTE:** Don't change the port number. If you don't know what I'm talking about, ignore this note.

**Step 7)** When you're done, click on 'File', then 'Save'. You can now exit this window.

**Step 8)** Download one of the files below that corresponds to the game you chose to use from **Step 1**

* [Brain Age/ Brain Training](https://github.com/FIX94/haxchi/releases/download/v1.7/brainage.zip)
* [Kirby: Squeak Squad /Kirby: Mouse Attack](https://github.com/FIX94/haxchi/releases/download/v1.7/kirby.zip)
* [Legend of Zelda: Phantom Hourglass, The](https://github.com/FIX94/haxchi/releases/download/v1.7/zeldaph.zip)
* [Mario Kart DS](https://github.com/FIX94/haxchi/releases/download/v1.7/mariokartds.zip)
* [New Super Mario Bros.](https://github.com/FIX94/haxchi/releases/download/v1.7/newsmb.zip)
* [Starfox Command](https://github.com/FIX94/haxchi/releases/download/v1.7/sfcommand.zip)
* [Super Mario 64 DS](https://github.com/FIX94/haxchi/releases/download/v1.7/sm64ds.zip)
* [WarioWare: Touched](https://github.com/FIX94/haxchi/releases/download/v1.7/wwtouched.zip)
* [Yoshi's Island DS](https://github.com/FIX94/haxchi/releases/download/v1.7/yoshids.zip)
* [Yoshi's Touch & Go](https://github.com/FIX94/haxchi/releases/download/v1.7/yoshitouchandgo.zip)

**Step 9)** Rename the file you chose to download to 'rom.zip'. *(Don't rename the file in the .zip, you just need to rename the .zip file itself.)*

* brainage.zip ---> rom.zip
* kirby.zip ---> rom.zip
* wwtouched.zip ---> rom.zip
* yoshids.zip ---> rom.zip
* etc

**Step 10)** Put 'rom.zip' into the 'wupserver' folder.

**Step 11)** Get back into the 'wupserver' folder. Hold the 'Shift' key and right-click somewhere in empty space of the folder. Select 'Open command window here'. A command prompt will pop up.

**Step 12)** Type (or copy/ paste using the CTRL+C and CTRL+V commands) this into the command prompt:

> python -i wupclient.py

You should be seeing 3 lines of numbers that look something like this:

* 0x1XXXXX
* 0x0
* 0x0

The Xs being whatever number, this is normal and that means you've successfully connected to your Wii U.

* **NOTE:** People have been reporting that the Wii U might freeze/ hang at this point when the wupclient makes the connection. /u/mbaran has solved this by compiling the 'fw.img' again with [Python 2.7](https://github.com/FlimFlam69/WiiUTutorial/wiki/3:-IOSUhax-and-Haxchi#compiling-iosuhax).

**Step 13)** If your DS virtual console game has been installed to the internal storage, copy/ paste (using the CTRL+C and CTRL+V commands) the following:

> w.up("rom.zip", "/vol/storage_mlc01/usr/title/00050000/XXXXXXXX/content/0010/rom.zip")

* Replace the X's with the **last 8 digits** of the game's title ID.

Otherwise, if you installed the DS virtual console game to the USB HDD, copy/ paste (using the CTRL+C and CTRL+V commands) the following:

> w.up("rom.zip", "/vol/storage_usb01/usr/title/00050000/XXXXXXXX/content/0010/rom.zip")

* Replace the X's with the **last 8 digits** of the game's title ID.

* **NOTE:** Do a simple google search to find your games title ID. Do not share or link to them on /r/WiiUHacks. Failing to comply will result in a ban, no exceptions.

**Step 14)** Hit enter in the command prompt. Give it about 10-20 seconds. Exit the command prompt. 

**Step 15)** Test your chosen DS virtual console game on the Wii U. If it all went well, you should be booting right into the homebrew launcher!

&nbsp;

## Making Your Haxchi Title Look *Good* [Optional]

So now you've gotten Haxchi all set. Just one problem... it still looks like a DS virtual console game. Lets fix it!
 
**Step 1)** Install [Notepad++](https://notepad-plus-plus.org/download/v7.2.html) You'll need this later.

**Step 2)** Download these [replacement graphics](https://drive.google.com/open?id=0BzJAGHWBJ_5sTDVRWFJzZ0FTa1E) (When I find out who made these I'll give them credit) and unzip the contents of **either** the 'hbl' folder or the 'cfw' folder into the 'wupserver' folder.

* **NOTE:** I'm talking about the same 'wupserver' folder we've been using for the last few sections. If you don't have it for whatever reason, you can download it from [dimok's fork of IOSUhax.](https://github.com/dimok789/iosuhax/archive/master.zip)

**Step 3)** Turn on your Wii U, get to the Homebrew Launcher using your preferred method, and launch CFW Booter. When the system menu pops up, hop onto the computer you're working on.

**Step 4)** Get into the 'wupserver' folder. Hold the 'Shift' key and right-click somewhere in empty space of the folder. Select 'Open command window here'. A command prompt will pop up.

* **NOTE:** If you haven't edited 'wupclient.py' to include your Wii U's IP address, this won't work. I've outlined this in the previous two sections.

**Step 5)** Type (or copy/ paste using the CTRL+C and CTRL+V commands) this into the command prompt:

> python -i wupclient.py

You should be seeing 3 lines of numbers that look something like this:

* 0x1XXXXX
* 0x0
* 0x0

The Xs being whatever number, this is normal and that means you've successfully connected to your Wii U.

**Step 6)** Use the following command to grab the Haxchi title's 'meta.xml':

* If the title is on the system memory: 
> w.dl("/vol/storage_mlc01/usr/title/00050000/XXXXXXXX/meta/meta.xml")

* If the title is on USB: 
> w.dl("/vol/storage_ucb01/usr/title/00050000/XXXXXXXX/meta/meta.xml")
 
Replace the X's with the **last 8 digits** of the game's title ID.

* **NOTE:** Do a simple google search to find your games title ID. Do not share or link to them on /r/WiiUHacks. Failing to comply will result in a ban, no exceptions.

**Step 7)** Get to the 'wupserver' folder. Right-click 'meta.xml' and click 'Edit with Notepad++'

**Step 8)** On Lines **73**, **85**, and **97** - you can edit the titles to whatever you want. So, for example on Line 73, you will see something like this:

> longname_en type="string" length="512">Mario Kart DS</longname_en

And you can actually change it to this:

> longname_en type="string" length="512">Homebrew Launcher</longname_en

And so on with lines **85** and **97**.

* **NOTE:** Don't edit anything else, or this won't work.

**Step 9)** When you're done, click on 'File', then 'Save'. You can now exit this window.

**Step 10)** Get back to the command prompt. (If you've exited the command prompt, or the connection timed out for whatever reason, just repeat **Step 4** and **Step 5**)

**Step 11)** Enter in the following commands **one at a time**:

* If the title is on the system memory: 

> w.up("meta.xml", "/vol/storage_mlc01/usr/title/00050000/XXXXXXXX/meta/meta.xml")

> w.up("bootTvTex.tga", "/vol/storage_mlc01/usr/title/00050000/XXXXXXXX/meta/bootTvTex.tga")

> w.up("bootSound.btsnd", "/vol/storage_mlc01/usr/title/00050000/XXXXXXXX/meta/bootSound.btsnd")

> w.up("iconTex.tga", "/vol/storage_mlc01/usr/title/00050000/XXXXXXXX/meta/iconTex.tga")

> w.up("bootDrcTex.tga", "/vol/storage_mlc01/usr/title/00050000/XXXXXXXX/meta/bootDrcTex.tga")

* If the title is on USB: 

> w.up("meta.xml", "/vol/storage_usb01/usr/title/00050000/XXXXXXXX/meta/meta.xml")

> w.up("bootTvTex.tga", "/vol/storage_usb01/usr/title/00050000/XXXXXXXX/meta/bootTvTex.tga")

> w.up("bootSound.btsnd", "/vol/storage_usb01/usr/title/00050000/XXXXXXXX/meta/bootSound.btsnd")

> w.up("iconTex.tga", "/vol/storage_usb01/usr/title/00050000/XXXXXXXX/meta/iconTex.tga")

> w.up("bootDrcTex.tga", "/vol/storage_usb01/usr/title/00050000/XXXXXXXX/meta/bootDrcTex.tga")

Replace the X's with the **last 8 digits** of the game's title ID.

* **NOTE:** This won't work unless you've followed **Step 2**

* **NOTE 2:** Each file, besides 'meta.xml' may take a few minutes to complete. If you see a number that starts with '0x' that keeps rising, that means the file is currently being uploaded. When you finally see a (random) solid number like 567 or 33, that file is done uploading and it's safe to enter in the next command (or exit the command prompt when you're done.)

**Step 12)** Reboot you're Wii U.

When you turn on the Wii U again, you should be greeted with a real good looking Haxchi button! 

* **NOTE:** If an unexpected error occurs at some point during the transfers and the Haxchi title ceases to work, you will have to re-download the chosen DS virtual console game from the eShop and start over with the last section from **Step 8**

&nbsp;

## Regionhax [Optional]

**UPDATE:** Regionhax is now only good for making your sysNAND region free. Compiling Dimok's latest IOSUhax and using it via 'CFW Booter' will allow you to launch games from any region.

Before we move on to talking about the [Brazillian Title Install Method](https://github.com/FlimFlam69/WiiUTutorial/wiki/4:-Brazillian-Title-Install-Method), you might want to look into making your Wii U region free. [Ne2buntu of GBATemp](http://gbatemp.net/threads/regionhax-how-to-get-regionfree-on-wiiu.448468/) figured out how to do just that, and it's pretty simple! I'm pretty much just retelling how [Ne2buntu](http://gbatemp.net/threads/regionhax-how-to-get-regionfree-on-wiiu.448468/) explained it, but again - if you're into following my format... keep on reading!

----------------------------------------------------------------------------------------------------------------------

**BRICK WARNING:** Although simple, this is somewhat of a dangerous procedure. We will be editing a very important file, and if you edit anything other than what I tell you to modify, **you could absolutely brick your Wii U**. Proceed with caution. You have been warned

**I am not responsible for any bricks you may cause.**

----------------------------------------------------------------------------------------------------------------------

**Step 1)** Install [Notepad++](https://notepad-plus-plus.org/download/v7.2.html) if you haven't already. You'll need this later.

**Step 2)** Turn on your Wii U, get to the Homebrew Launcher using your preferred method, and launch CFW Booter. When the system menu pops up, hop onto the computer you're working on.

**Step 3)** Get into the 'wupserver' folder. Hold the 'Shift' key and right-click somewhere in empty space of the folder. Select 'Open command window here'. A command prompt will pop up.

* **NOTE:** I'm talking about the same 'wupserver' folder we've been using for the last few sections. If you don't have it for whatever reason, you can download it from [dimok's fork of IOSUhax](https://github.com/dimok789/iosuhax/archive/master.zip)

* **NOTE 2:** If you haven't edited 'wupclient.py' to include your Wii U's IP address, this won't work. I've covered this in the previous sections.

**Step 4)** Type (or copy/ paste using the CTRL+C and CTRL+V commands) this into the command prompt:

> python -i wupclient.py

You should be seeing 3 lines of numbers that look something like this:

* 0x1XXXXX
* 0x0
* 0x0

The Xs being whatever number, this is normal and that means you've successfully connected to your Wii U.

**Step 5)** Type (or copy/ paste using the CTRL+C and CTRL+V commands) this into the command prompt:

> w.dl("/vol/system_slc/config/sys_prod.xml")

This will download 'sys_prod.xml' to your 'wupserver' folder.

**Step 6)** Right-click 'sys_prod.xml' and select 'Edit with Notepad++'.

**Step 7)** On *line 6* you should see this:

> game_region type="unsignedInt" length="4" access="700">X</game_region

The X represents your region code. Whatever number is there, all you have to do is replace that number with **119**. So now it should look like this:

> game_region type="unsignedInt" length="4" access="700">119</game_region

* **NOTE:** Before proceeding, you need to **TRIPLE CHECK** that you actually changed the number to **119**. If this value is wrong, it could lead to a brick. 

* **NOTE 2:** Did you triple check it? Good. Check it one more time. The number should be **119**.

**Step 8)** When you're done, click on 'File', then 'Save'. You can now exit this window.

**Step 9)** Get back to the command prompt. (If you've exited the command prompt, or the connection timed out for whatever reason, just repeat **Step 3** and **Step 4**)

**Step 10)** Type (or copy/ paste using the CTRL+C and CTRL+V commands) this into the command prompt:

> w.up("sys_prod.xml", "/vol/system_slc/config/sys_prod.xml")

**Step 11)** Wait for it to finish uploading, then reset your Wii U.

If your Wii U boots up to the system menu, congratulations! You've managed to make the Wii U region free, and you didn't brick it. Nice!! 

&nbsp;

## *Back to [Table of Contents](https://github.com/FlimFlam69/WiiUTutorial/wiki)*
## *Continue to [Brazillian Title Install Method](https://github.com/FlimFlam69/WiiUTutorial/wiki/4:-Brazillian-Title-Install-Method)*