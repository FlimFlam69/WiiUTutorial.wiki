# FlimFlam69's 5.5.1 IOSU + Kernel Exploit Guide

**LATEST // EXPLOITABLE // RECOMMENDED FIRMWARE:** 5.5.1 

Your Wii U is in no danger if you decide to run an exploit. This is a very safe procedure, and a relatively simple one at that. Were not soldering anything, or preforming kind of hardware mods; all you need is an **SD card**, your **computer** (with the ability to write to an SD card), the **internet** (with a wireless router), and a **Wii U**.

If you have any other questions, check the [**F.A.Q.**](https://www.reddit.com/r/WiiUHacks/wiki/faq) first before you ask in the Q&A thread! I will try my best to answer any questions.

## **Announcements**

* To better adhere to subreddit guidelines and policies regarding piracy, I will be removing the **Brazilian Title Install Method** from the wiki. This will be eventually replaced by a guide that outlines how to use **disc2app**, which is a great and easy tool to convert your physical Wii U games into digital titles. If you are not familiar with the Brazilian method, get acquainted now while you still can. 

* The latest versions of **Haxchi** and **Coldboot Haxchi** both have built-in CFW functions. If you're not using redNAND, you should be using these functions instead of **Mocha CFW**.

* If you get an error code in the **WUP Installer MOD** when **HaxchiFW** has been applied and you're trying to install a Virtual Console title, an eShop title, DLC, or an out-of-region title, then you're doing something incorrectly. This is a problem that has popped up more than a few times and I wanted to address it here. The only thing I can say is to double check *all of your work* and run through everything again.

* If you have a question - please ask on the [**/r/WiiUHacks Q&A thread**](https://www.reddit.com/r/WiiUHacks/comments/5hbn9v/wiiu_hacking_qa_general_why_does_my_console_not/) or the [**Nintendo Homebrew Discord**](https://discord.gg/C29hYvh). Issues/ tickets should only be made if you have a correction to be made in the guide.

## **Table of Contents**

### 0) [Starter Pack Setup](https://github.com/FlimFlam69/WiiUTutorial/wiki/0:-Starter-Pack)
If you plan on going through the whole guide, this should be your first stop. This section shows you how to setup your SD card correctly, what software to download, and where that software should go on the SD card. It is not required to start here, but I would recommend it. This part of the guide contains the following sections:

* **Guide Prep Work:** *Making Your Own Starter Pack*

### 1) [Blocking Updates From Nintendo](https://github.com/FlimFlam69/WiiUTutorial/wiki/1:-Blocking-Updates-From-Nintendo)

Before we get started exploiting the Wii U, we should set the console up to block updates from Nintendo. If your Wii U goes above the latest firmware (5.5.1), you may lose your ability to get to the homebrew launcher and all the other fun stuff. This part of the guide contains the following sections:

* Dualhax
* Blocking Updates with a Proxy Server  
* Router URL Blocking
* Disable Automatic Software Downloads

### 2) [Preparing & Running the Kernel Exploit](https://github.com/FlimFlam69/WiiUTutorial/wiki/2:-Preparing-&-Running-the-Kernel-Exploit)

This is where the fun begins! In this section, we'll be setting up the SD card so we can run the kernel exploit. There are a couple way to go about doing this and we'll explore some of those options. This part of the guide contains the following sections:
  
* **Kernel Exploit Prep Work:** *Setting up Your SD Card* 
* **Running the Kernel Exploit:** *The Easy Way* 
* **Running the Kernel Exploit:** *The Self-Hosting Way* 
* **Running the Kernel Exploit:** *Self-Hosting and Taking Your Wii U Offline* 

### 3) [Installing HaxchiFW & The Homebrew Launcher Channel](https://github.com/FlimFlam69/WiiUTutorial/wiki/3:-Installing-HaxchiFW-&-The-Homebrew-Launcher-Channel)

We'll be installing Haxchi to run homebrew off the system menu. But we won't be launching just any kind of homebrew - because we're going to boot into Haxchi's built in custom firmware that I like to call, HaxchiFW. This will then allow us to install the Homebrew Launcher Channel directly to our system menu, so we won't have to use a network to get into the Homebrew Launcher again. This part of the guide contains the following sections:
   
* Obtaining a Compatible Haxchi Title   
* HaxchiFW & The Homebrew Launcher Channel

### 4) [Installing redNAND with Mocha CFW](https://github.com/FlimFlam69/WiiUTutorial/wiki/4:-Installing-redNAND-with-Mocha-CFW)

**Optional:** redNAND is short for 'Redirected NAND'. Simply put, it's your system menu running on your SD card instead of internally in the Wii U - with all the same features as HaxchiFW. This means if you install something bad or screw up badly, it's okay! Your Wii U isn't a brick, you just screwed up the files on the SD card. This part of the guide contains the following sections:

   * redNAND & Mocha CFW
   * Installing Mocha CFW with redNAND
   * Installing Haxchi for Mocha CFW with redNAND

### 5) [Installing Coldboot Haxchi](https://github.com/FlimFlam69/WiiUTutorial/wiki/5:-Installing-Coldboot-Haxchi)

**Optional:** If you have been following the guide up until now, we can now run IOSUhax from the system menu via Haxchi. What we're going to do now is run it when you start the Wii U from the get go. This means that when you turn your Wii U on, your system menu will be signature patched automatically. 

**Proceed with caution:** *This is an optional procedure.* Right now Coldboothax is still very early in development. Because of this, there are numerous ways you can brick your Wii U before and after using this method. Please read through all the brick warnings in this section. I am not responsible for any bricked Wii Us.

This part of the guide contains the following sections:

* **Coldboothax:** Installing Coldboot Haxchi
* **Coldboothax:** Accessing the Coldboot Haxchi Menu
* **Coldboothax:** Uninstalling Coldboot Haxchi
* Restoring Haxchi

### 6) [Brazilian Title Install Method](https://github.com/FlimFlam69/WiiUTutorial/wiki/6:-Brazilian-Title-Install-Method)

This is an alternative to loadiine. In a nutshell, we will be installing any game of your choosing to the Wii U itself. This means that if you have an external USB HDD formatted to the Wii U's file format, then you will be able to install whatever game to that USB drive and run it. Going online with these titles **will** work.

**Disclaimer:** /r/WiiUHacks does not condone piracy. In this section I will be presenting tools that access Nintendo's servers to download titles in the desired format for this tutorial. This same method displayed can be used to download content illegally; which we are in no way responsible for your actions regardless of what you chose to do.

This part of the guide contains the following sections:

   * **Phase 1:** uTikDownloadHelper
   * **Phase 2:** Formatting the USB HDD
   * **Phase 3:** Setting up the SD card and Installing our Game
   * Additional Notes
   
### 7) [vWii Modding](https://github.com/FlimFlam69/WiiUTutorial/wiki/7:-vWii-Modding)

vWii translates to *Virtual Wii* which is the Wii U's built in Wii. It is very moddable, and the methods we use today have changed a little bit! It's much more painless than what it used to be from a couple of years ago, and I've written this section to make it as easy as possible! This part of the guide contains the following sections:

* Wuphax - Installing the Homebrew Channel
* Dumping the vWii's NAND
* IOS One-by-One Dumping (Optional)
* cIOS Installation
* Additional Information

### 8) [The /r/WiiUHacks Wiki](https://www.reddit.com/r/WiiUHacks/wiki/index)

Looking for guides on how to use things like Saviine or nnupatcher? Are you looking for a F.A.Q. page to troubleshoot problems you may be running into? Check out the [/r/WiiUHacks Wiki](https://www.reddit.com/r/WiiUHacks/wiki/index)! I, along with the community, will be updating the wiki with all sorts of things in the future.