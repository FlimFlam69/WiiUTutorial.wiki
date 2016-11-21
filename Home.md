# FlimFlam69's 5.5.1 IOSU + Kernel Exploit Guide

**LATEST // EXPLOITABLE // RECOMMENDED FIRMWARE:** 5.5.1 

Your Wii U is in no danger if you decide to run an exploit. This is a very safe procedure, and a relatively simple one at that. Were not soldering anything, or preforming kind of hardware mods; all you need is your **computer** (with the ability to write to an SD card), the **internet** (with a wireless router), a **Wii U**, and an **SD card**.

If you have any other questions, check the [F.A.Q.](https://github.com/FlimFlam69/WiiUTutorial/wiki/7:-Frequently-Asked-Questions) first before you ask! I will try my best to answer any questions.

## **Table of Contents**

### 1) [Blocking Updates From Nintendo](https://github.com/FlimFlam69/WiiUTutorial/wiki/1:-Blocking-Updates-From-Nintendo)
  
Before we get started exploiting the Wii U, we should set the console up to block updates from Nintendo. If your Wii U goes above the latest firmware (5.5.1), you may lose your ability to get to the homebrew launcher and all the other fun stuff. This part of the guide contains the following sections:
  
* Chncdcksn hax
* Router URL Blocking
* Disable Automatic Software Downloads

### 2) [Preparing & Running the Kernel Exploit](https://github.com/FlimFlam69/WiiUTutorial/wiki/2:-Preparing-&-Running-the-Kernel-Exploit)

This is where the fun begins! In this section, we'll be setting up the SD card so we can run the kernel exploit. There are a couple way to go about doing this and we'll explore some of those options. This part of the guide contains the following sections:
  
* **Kernel Exploit Prep Work:** *Setting up Your SD Card* 
* **Running the Kernel Exploit:** *The Easy Way* 
* **Running the Kernel Exploit:** *The Self-Hosting Way* 
* **Running the Kernel Exploit:** *Self-Hosting and Taking Your Wii U Offline* 

### 3) [IOSUhax and Haxchi](https://github.com/FlimFlam69/WiiUTutorial/wiki/3:-IOSUhax-and-Haxchi)

Now let's get our hands a little dirtier! Now that we can get into the Homebrew Launcher, lets install it to the System Menu so we don't need any wireless connections anymore to run hacks or homebrew. Also, while were playing with IOSUhax stuff - let's look into making your Wii U region free before we move on. 

**Note:** If you've come looking for information on redNAND, you should read up on it [here.](https://gbatemp.net/threads/how-to-setup-rednand-w-sigpatches.446818/)

This part of the guide contains the following sections:
   
   * Compiling IOSUhax
   * Running IOSUhax
   * Finding your Wii U's IP address
   * Using Haxchi
   * Making Your Haxchi Title Look Good **[Optional]**
   * Regionhax **[Optional]**

### 4) [Brazillian Title Install Method](https://github.com/FlimFlam69/WiiUTutorial/wiki/4:-Brazillian-Title-Install-Method)

This is an alternative to loadiine. In a nutshell, we will be installing any game of your choosing to the Wii U itself. This means that if you have an external USB HDD formatted to the Wii U's file format, then you will be able to install whatever game to that USB drive and run it. Going online with these titles **will** work.

**Disclaimer:** /r/WiiUHacks does not condone piracy. In this section I will be presenting tools that access Nintendo's servers to download titles in the desired format for this tutorial. This same method displayed can be used to download content illegally; which we are in no way responsible for your actions regardless of what you chose to do.

This part of the guide contains the following sections:

   * **Phase 1:** uTikDownloadHelper
   * **Phase 2:** Formatting the USB HDD
   * **Phase 3:** Setting up the SD card and Installing our Game
   * Additional Notes
   
### 5) [And Other Various Things...](https://github.com/FlimFlam69/WiiUTutorial/wiki/5:-And-Other-Various-Things...)

In this section, we'll be exploring miscellaneous procedures that will either solve some problems, or enhance the overall user experience. This part of the guide contains the following sections:
   
   * nnupatcher: eShop Access with Dualhax/ Router URL Blocking
   * Saviine: Injecting Saves
   * Saviine: Dumping Saves
   * SD Card Mount Failed Error
   * Nintendo DS Virtual Console Injection
   * NES & SNES Virtual Console Injection
   * Games Won't Show up in Loadiine
   * Virtual Console Manual Crash Fix
   * Importing and Exporting DS Saves from VC

### 6) [vWii Modding](http://gbatemp.net/threads/simple-guide-to-install-cios-on-vwii-backup-nand-and-keys.339890/)

vWii translates to *Virtual Wii* which is the Wii U's built in Wii. It is very moddable, and the methods we use today haven't changed very much. (There is currently a new way to mod the vWii via IOSU hacks outside of vWii functionality, and if you want to try that then [here's FIX94's guide.](http://gbatemp.net/threads/wuphax-hacking-vwii-with-iosuhax.446786/)) This guide was written by [Truth] of GBATemp, and I used this guide to hack my own vWii.

### 7) [Frequently Asked Questions](https://github.com/FlimFlam69/WiiUTutorial/wiki/7:-Frequently-Asked-Questions)