Now let's get our hands a little dirtier! Now that we can get into the Homebrew Launcher, lets install it to the System Menu so we don't need any wireless connections anymore to run hacks or homebrew.

* *This is written with the assumption that you are running Windows.*
* *This is written with the assumption that you have set up your SD card as instructed by the [Preparing & Running the Kernel Exploit](https://github.com/FlimFlam69/WiiUTutorial/wiki/2:-Preparing-&-Running-the-Kernel-Exploit) section. I specifically want the Homebrew Launcher in the correct spot on your SD card*

## Compiling IOSUhax

Right off the bat, I want to let everyone know that I am basically retelling [FIX94's guide on building IOSUhax](http://gbatemp.net/threads/building-iosuhax-on-windows.447023/). Not only has he done so much for the scene, he has also done a very good job at explaining how to do compile his fork of Smea's IOSUhax. If you would like to go check out his guide, I've already linked you to the original thread two sentences ago. If you like the format I've been writing this guide in, keep reading!

**Step 1)** [Download & Install Python 3.5.](https://www.python.org/ftp/python/3.5.2/python-3.5.2.exe) Before installation, you will see a checkbox next to some text that says '**Add Python 3.5 to PATH**'. Make sure that checkbox is clicked/ checked, and you can proceed with the installation.

**Step 2)** Open a command prompt. 
* You can do this by using the Windows + R shortcut for 'Run'. A textbox should appear, type 'cmd' and hit enter.
* You can also hit the 'Start' button in Windows and find 'Run' that way. A textbox should appear, type 'cmd' and hit enter.

**Step 3)** If you installed Python from the provided link from **Step 1**, copy and paste the following into the command prompt using the CTRL+C and CTRL+V commands.

>pip install --use-wheel --no-index --find-links=https://github.com/sfbahr/PyCrypto-Wheels/raw/master/pycrypto-2.6.1-cp35-none-win32.whl pycrypto

This will install pycrypto automatically to your computer. You can close the command prompt now.

**Step 4)** [Download the devkitpro updater.](https://sourceforge.net/projects/devkitpro/files/latest/download) When you initiate the install, you'll come to a window that gives you a bunch of options of what to install. You can uncheck everything *except* for **Minimal System** and **devkitARM**. After that, proceed with the installation until it's finished.

**Step 5)** [Download FIX94's pre-compiled armips.](https://mega.nz/#!Mw5UVTTB!8DFGcSAj5APcYy6nJrwXdLiDITTCJT8xKXAqepXEU-w) Place 'armips.exe' in the following directory:

* C:\devkitPro\msys\bin

**Step 6)** [Download FIX94's fork of IOSUhax.](https://github.com/FIX94/iosuhax/archive/master.zip) Extract the contents of this zip into an empty directory, but make sure the directory's name does not contain any empty spaces. For example:

* 'C:\my folder\iosuhax' is **INCORRECT**
* 'C:\my_folder\iosuhax' is **CORRECT**

**Step 7)** In the directory you just unzipped IOSUhax to, go into the 'bin' folder. Right-click the 'getfwimg.py' file and under the new 'Edit with IDLE' option, click 'Edit with IDLE'.

**Step 8)** Towards the top of the editable notepad-like window that pops up, you will see this:

>wiiu_common_key = "you have to insert this yourself"

>starbuck_ancast_key = "you have to insert this yourself"

Within those parenthesis, enter in the Wii U Common Key and Starbuck Ancast Key. When you're done, click on 'File', then 'Save'. You can now exit this window.

* **NOTE:** Sharing/ Linking to these keys on /r/WiiUHacks will result in a ban, no exceptions. You can find these keys with a simple Google search.  

**Step 9)** Get to the root directory of the folder you extracted IOSUhax to. Hold the 'Shift' key and right-click somewhere in empty space of the folder. Select, 'Open command Window Here'. A command prompt will pop up.

**Step 10)** Type 'make' into the command prompt. This will give you a compiled 'fw.img' in the root directory.

And with that, you have successfully compiled your own IOSUhax. Let's move on and use it!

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

If all goes well, you should be seeing some red screens - but ultimately you will be brought back to the system menu. Congratulations, you are now running FIX94's branch of IOSUhax! Now that we know the 'fw.img' works, we know that something called 'wupserver' is running in the background on your Wii U. This allows us to modify stuff on the Wii U over a network, so you can imagine this is dangerous if you don't know what you're doing... but we'll get back to this later.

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

**Step 1)** From the eShop, you will need to *legitamately* own and install one of the following DS virtual console games:

> Brain Age/ Brain Training

> Yoshi's Island DS

> Kirby: Squeak Squad /Kirby: Mouse Attack

> WarioWare: Touched

* **NOTE:** Currently, Brain Age is the cheapest ($6.99) on the eShop. If you already own one of these games, you can proceed. We will be replacing files in the VC game you choose to use, so they will be rendered unplayable. If you wish to play the game again you can delete it and then redownload it from the eShop - though that will completely dismantle the work we accomplish in this section. 

* **NOTE 2:** You can install the game to the internal storage, or to a USB HDD. In any case, know where the DS VC game was installed to.

**Step 2)** Turn on your Wii U, get to the Homebrew Launcher using your preferred method, and launch CFW Booter.

* **NOTE:** I'm assuming you've read and followed the last three sections up to this point.

**Step 3)** Now that IOSUhax is on and running, this means wupserver is running in the background. Hop back over to your computer. 

**Step 4)** Go to the IOSUhax folder, where you compiled 'fw.img' in the first section. Go into the wupserver folder.

**Step 5)** Right-click the 'wupclient.py' file and under the 'Edit with IDLE' option, click 'Edit with IDLE'.

**Step 6)** An editable notepad-like window will pop up. On line 29, you will see an IP address. Replace this address with the one you found in the last section. (The one I told you to write down.)

**Step 7)** When you're done, click on 'File', then 'Save'. You can now exit this window.

**Step 8)** Download one of the files below that corresponds to the game you chose to use from **Step 1**

* [Brain Age/ Brain Training](https://github.com/FIX94/haxchi/releases/download/v1.4/brainage.zip)
* [Kirby: Squeak Squad /Kirby: Mouse Attack](https://github.com/FIX94/haxchi/releases/download/v1.4/kirby.zip)
* [WarioWare: Touched](https://github.com/FIX94/haxchi/releases/download/v1.4/wwtouched.zip)
* [Yoshi's Island DS](https://github.com/FIX94/haxchi/releases/download/v1.4/yoshids.zip)

**Step 9)** Rename the file you chose to download to 'rom.zip'.

* brainage.zip ---> rom.zip
* kirby.zip ---> rom.zip
* wwtouched.zip ---> rom.zip
* yoshids.zip ---> rom.zip

**Step 10)** Put 'rom.zip' into the 'wupserver' folder.

**Step 11)** Get back into the 'wupserver' folder. Hold the 'Shift' key and right-click somewhere in empty space of the folder. Select 'Open command window here'. A command prompt will pop up.

**Step 12)** Type (or copy/ paste using the CTRL+C and CTRL+V commands) this into the command prompt:

> python -i wupclient.py

You should be seeing 3 lines of numbers that look something like this:

* 0x1XXXXX
* 0x0
* 0x0

The Xs being whatever number, this is normal and that means you've successfully connected to your Wii U.

**Step 13)** If your DS virtual console game has been installed to the internal storage, copy/ paste (using the CTRL+C and CTRL+V commands) the following:

> w.up("rom.zip", "/vol/storage_mlc01/usr/title/00050000/XXXXXXXX/content/0010/rom.zip")

* Replace the X's with the **last 8 digits** of the game's title ID.

Otherwise, if you installed the DS virtual console game to the USB HDD, copy/ paste (using the CTRL+C and CTRL+V commands) the following:

> w.up("rom.zip", "/vol/storage_usb01/usr/title/00050000/XXXXXXXX/content/0010/rom.zip")

* Replace the X's with the **last 8 digits** of the game's title ID.

* **NOTE:** Do a simple google search to find your games title ID. Do not share or link to them on /r/WiiUHacks. Failing to comply will result in a ban, no exceptions.

**Step 14)** Hit enter in the command prompt. Give it about 10-20 seconds. Exit the command prompt. 

**Step 15)** Test your chosen DS virtual console game on the Wii U. If it all went well, you should be booting right into the homebrew launcher!

* **NOTE:** When you run the Homebrew Launcher and go back to the system menu, using the modified DS Virtual Console game will crash/ freeze the Wii U. Use Mii Maker to get back into the Homebrew Launcher.

## Making Things Look Pretty (Optional)
~Under construction~

Alright, so now we got our Homebrew Launcher booting from the DS Virtual Console game using Haxchi. Although that's pretty sweet in its own right, it doesn't look like a Homebrew Launcher. In this section, I'll be showing you how to replace the graphics, sound, and meta.xml of your DS virtual console game to make it look like a legitimate Homebrew Launcher!

* This is totally optional, you don't need to proceed with this section - this is just here for the people who aren't thrilled with the icon's aesthetic on the system menu.

* We need to use wupserver again, so make sure your Wii U and the PC you'll be working with are connected to the same network.

**Step 1)** Turn on your Wii U. Get into the Homebrew Launcher with your preferred method and launch 'CFW Booter'. (If you followed the last sections, this should be booting FIX94's fork of IOSUhax.)

**Step 2)** After booting IOSUhax and you've reached the system menu, leave your Wii U on and hop on over to your PC.

**Step 3)** Get into the folder that has your 'wupclient.py' (If you followed the last sections, it should be in the 'wupserver' folder you got when you downloaded FIX94's fork of IOSUhax.) 

**Step 4)** Hold the 'Shift' key and right-click somewhere in empty space of the folder. Select 'Open command window here'. A command prompt will pop up.

**Step 5)** Type (or copy/ paste using the CTRL+C and CTRL+V commands) this into the command prompt:

> python -i wupclient.py

You should be seeing 3 lines of numbers that look something like this:

* 0x1XXXXX
* 0x0
* 0x0

The Xs being whatever number, this is normal and that means you've successfully connected to your Wii U.

**Step 6)** As a precaution, we need to dump the meta files from your modded DS virtual console game. If your modded DS virtual console game is installed to the internal storage, use the following commands **one at a time:** 

> w.dl("/vol/storage_mlc01/usr/title/00050000/XXXXXXXX/meta/meta.xml")
> w.dl("/vol/storage_mlc01/usr/title/00050000/XXXXXXXX/meta/bootTvTex.tga")
> w.dl("/vol/storage_mlc01/usr/title/00050000/XXXXXXXX/meta/bootSound.btsnd")
> w.dl("/vol/storage_mlc01/usr/title/00050000/XXXXXXXX/meta/iconTex.tga")
> w.dl("/vol/storage_mlc01/usr/title/00050000/XXXXXXXX/meta/bootDrcTex.tga")

* Replace the X's with the **last 8 digits** of the game's title ID.

Otherwise, If your game is installed to USB - use the following commands **one at a time:**:

> w.dl("/vol/storage_usb01/usr/title/00050000/XXXXXXXX/meta/meta.xml")
> w.dl("/vol/storage_usb01/usr/title/00050000/XXXXXXXX/meta/bootTvTex.tga")
> w.dl("/vol/storage_usb01/usr/title/00050000/XXXXXXXX/meta/bootSound.btsnd")
> w.dl("/vol/storage_usb01/usr/title/00050000/XXXXXXXX/meta/iconTex.tga")
> w.dl("/vol/storage_usb01/usr/title/00050000/XXXXXXXX/meta/bootDrcTex.tga")

* Replace the X's with the **last 8 digits** of the game's title ID.

* **NOTE:** Do a simple google search to find your games title ID. Do not share or link to them on /r/WiiUHacks. Failing to comply will result in a ban, no exceptions.

Each download will take about a minute or two to. As they're downloading, you'll see a number like '0xfe456g' constantly changing. This means the download is working. You'll know each download is done when you see a number that doesn't have an '0x' in front of it. When this number shows up, you're safe to input the next command.

**Step 7)** When you get through each command, all of your downloads will be in the folder you have 'wupclient.py' in. If you've been using the 'wupclient.py' from FIX94's fork of IOSUhax, these files will be in the 'wupserver' folder. You should be seeing these files:

* meta.xml
* bootTvTex.tga
* bootSound.btsnd
* iconTex.tga
* bootDrcTex.tga

&nbsp;
## *Back to [Table of Contents](https://github.com/FlimFlam69/WiiUTutorial/wiki)*
## *Continue to [Brazillian Title Install Method](https://github.com/FlimFlam69/WiiUTutorial/wiki/4:-Brazillian-Title-Install-Method)*