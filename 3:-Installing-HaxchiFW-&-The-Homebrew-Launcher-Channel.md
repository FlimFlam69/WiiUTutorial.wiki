**This is an optional procedure.**

Now that we can get into the Homebrew Launcher, we have a good entry point to start doing all kinds of fun stuff! In this particular section, we're going to be doing a couple things in to get the most out of the Wii U. 

We'll be installing Haxchi to run homebrew off the system menu. But we won't be launching just any kind of homebrew - because we're going to boot into Haxchi's built in custom firmware that I like to call, **HaxchiFW**. This will then allow us to install the **Homebrew Launcher Channel** directly to our system menu, so we won't have to use a network to get into the Homebrew Launcher again.

**HaxchiFW** uses IOSUhax to patch the system menu so we can do all sorts of cool stuff. More specifically - this will patch signature checks, meaning we can run whatever we want without having genuine permissions. Games that don't match your Wii U's region will also run!

* **Note:** If you are unable to buy a DS VC title, you can still run [**Mocha CFW** from the Homebrew Channel](https://github.com/FlimFlam69/WiiUTutorial/wiki/4:-Installing-redNAND-with-Mocha-CFW#installing-mocha-cfw-without-haxchi-rednand).

&nbsp;

## Obtaining a Compatible Haxchi Title

In order to successfully install Haxchi, you will need to *legitamately* own and install one of the following DS virtual console games:

| Compatible Haxchi Games        |
| ------------- |
| Animal Crossing: Wild World 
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
| Pokemon Mystery Dungeon: Explorers of the Sky
| Pokemon Ranger |
| Pokemon Ranger: Guardian Signs | 
| Pokemon Ranger: Shadows of Almia |
| Starfox Command |
|  Super Mario 64 DS |
|  Wario: Master of Disguise |
|  WarioWare: Touched |
|  Yoshi's Island DS |
|  Yoshi's Touch & Go |

* **NOTE:** Currently, Brain Age is the cheapest ($6.99) on the eShop. If you already own one of these games, you can proceed. We will be replacing files in the VC game you choose to use, so they will be rendered unplayable. If you wish to play the game again you can delete it and then redownload it from the eShop - though that will completely dismantle the work we accomplish in this section. 

* **NOTE 2:** If you've had Brain Age/ Brain Training installed on your Wii U for a while, try deleting it and redownloading the game from the eShop. Older versions of the game will not work with Haxchi. 

* **NOTE 3:** In order for this to work, the game **MUST** be on the Wii U internal storage. After we're done creating Haxchi, you can move it to your USB device if you choose to do so.

* **NOTE 4:** If you don't already own one of these games, you need to remove any kind of update-blocking precautions you may be using to access the eShop. Once you're done, make sure to reapply update-blocking precautions.

* **NOTE 5:** If you didn't catch this little detail before, I'll say it again: you need to *legitimately* own one of these listed DS titles in order for this to work. No exceptions.

&nbsp;

## Installing HaxchiFW & The Homebrew Launcher Channel

* **NOTE:** If you took the time to go through the [**starter pack set-up tutorial**](https://github.com/FlimFlam69/WiiUTutorial/wiki/0:-Starter-Pack), you can skip to **Step 8**.

**Step 1)** Download the latest release of the [**Haxchi Installer**](https://github.com/FIX94/haxchi/releases)

**Step 2)** Extract the '**haxchi**' folder and '**wiiu**' folder into the root of your SD card.

**Step 3)** You need to download the latest release of the [**WUP Installer MOD**](https://github.com/Yardape8000/wupinstaller/releases/tag/y1.3)

**Step 4)** Extract the '**wiiu**' folder into the root of your SD card.

**Step 5)** Create a folder called '**install**' in the root of your SD card.

**Step 6)** Download the latest release of the [**Homebrew Launcher Channel**](https://github.com/dimok789/homebrew_launcher/releases). 

**Step 7)** Extract the contents of this .zip to the '**install**' folder on the root of your SD card.

**Step 8)** Download my modified [**config.txt**](https://drive.google.com/open?id=0BzJAGHWBJ_5sZjFaZ25Cc3o3VHM).

**Step 9)** Replace the '**config.txt**' located in the '**haxchi**' folder on the root of the SD card with the one you just downloaded.

**Step 10)** Put the SD card into the SD Card slot in your Wii U

**Step 11)** Turn on your Wii U, and get to the Homebrew Launcher using your preferred method, and launch the '**Haxchi Installer**'.

**Step 12)** A black screen will appear with the name of the app, and credits on the top. It will automatically detect compatible Haxchi titles installed on your Wii U's internal storage. Select the game and press '**A**'.

**Step 13)** It will give you a message that reads:

> This will install Haxchi. To remove it you have to delete and re-install the game. If you are sure press A, else press HOME.

Press '**A**' to install Haxchi.

**Step 14)** It should bring you back to the system menu. When it does, restart your Wii U. 

* **NOTE:** If it freezes after it says it's done installing, you can just hold the power button until the Wii U turns off. After that, turn the Wii U back on.

**Step 15)** Launch Haxchi. After about 30 seconds, it should reload the system menu. This means that you're now running **HaxchiFW**.

**Step 16)** Launch Haxchi again. While It's booting, hold '**B**'.

**Step 17)** You'll be looking at the WUP Installer MOD. Press '**A**' to install the Homebrew Launcher Channel.

**Step 18)** Press '**Home**' to exit when the installation has completed.

When you exit to the system menu, you'll see that the Homebrew Launcher Channel installed. You can now launch the Homebrew Channel directly from the system menu!

* Remember, every time you turn on the Wii U - you need to run the Haxchi title to turn on signature patches. You **cannot** use the Homebrew Launcher Channel unless you have **signature patches on**.

* Holding '**A**' while the Haxchi title is booting will also bring you to the homebrew launcher.

* Holding '**B**' while the Haxchi title is booting will now bring you to the WUP Installer MOD.

&nbsp;

## *Back to [Table of Contents](https://github.com/FlimFlam69/WiiUTutorial/wiki)*
## *Continue to [Installing redNAND with Mocha CFW](https://github.com/FlimFlam69/WiiUTutorial/wiki/4:-Installing-redNAND-with-Mocha-CFW)*