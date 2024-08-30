***This PAGE is in ACTIVE development.***
## Acquiring an Aquarius<sup>+</sup> ##
Now that you've had an overview of the **Aquarius<sup>+</sup>**, we hope you like what you've read. Some readers may already own an **Aquarius<sup>+</sup>** system, and we **thank you** for taking a chance on our scrappy little 8-Bit creation. But some of you are still sizing up it's potential, so we have a couple of options for you to get to work immediately on **Aquarius<sup>+</sup>** and the **plusBASIC** environment.

### Aquarius<sup>+</sup> Emulator ###
An **emulator** is a piece of software you run on a modern computer that looks and behaves like another (usually) older computer or game system. The **Aquarius<sup>+</sup>** Emulator can run on Windows, MacOS, and Linux, which means that you can take the system with you and work on the go. The emulator is updated with every new release of the system. Best of all, the software is FREE to download, install, and use... a truly no-risk/no-cost option for learning and using **Aquarius<sup>+</sup>**.
* ***If you already have the emulator installed, you MIGHT need to uninstall the old version first.***
* Click [HERE](https://github.com/fvdhoef/aquarius-plus/releases) for the newest release of **Aquarius<sup>+</sup>** software. The newest version is always listed at the top of the page.
* On the **Releases** page, scroll down and click the triangle to the left of the word **Assets** to make sure it's contents are listed:
  * **AquariusPlusEmu-Linux-Vx.xx.zip** - Version for Linux systems.
  * **AquariusPlusEmu-macOS-Vx.xx.zip** - Version for macOS systems.
  * **AquariusPlusEmu-Windows-Vx.xx.msi** - Version for Windows systems with "polite" installer.
    * Newer versions of Windows don't recognize this as a "reliable" installer, so navigating into the "Advanced options" of the warning will allow users to over ride and install this software.
    * The default "SD Card Directory" is stored in the user's Documents folder, but can be moved wherever desired from within the emulator menu.
  * **AquariusPlusEmu-Windows-x64-portable-Vx.xx.zip** - Standalone version for Windows systems. Can be installed and run from a removable drive or folder the user has permissions for.

### Aquarius<sup>+</sup> Hardware ###
The **Aquarius<sup>+</sup>** project is **open source**, meaning that all of the code and documentation needed to make or modify one is available for free (with appropriate attribution for non-commercial use). When mentioning **an Aquarius<sup>+</sup>**, we imply a **physical** device which includes a **PCB** (**P**rinted **C**ircuit **B**oard) with **components** attached/soldered to it (computer chips, ports & connectors, resistors, etc.), enclosed in a protective plastic **case** with openings that allow the ports and connectors to be accessed, along with a label and rubber feet. Some packages include an **SD memory card**, a **USB micro power cable**, or other accessories. Sometimes the **PCB** alone is available, allowing users to create and customize their own case. In any case, a [quick search of eBay using the phrase **Aquarius+ Computer**](https://www.ebay.com/sch/i.html?_from=R40&_trksid=p2334524.m570.l1313&_nkw=aquarius%2B+computer) should yield good results.

## Plugging Everything In ##
Rather than repeat information covered elsewhere in this Wiki, here are links to Quick Start setup guides for various versions of the **Aquarius<sup>+</sup>**:
* [Quick Start Guide for Standard](Quick-Start)
* [Quick Start Guide for Mini](Quick-Start-Mini)

## Updating the System ##
For the first year of its availability to the public from August 2023 to August 2024, the **Aquarius<sup>+</sup>** system software went from V0.8 to V0.33. This included many updates to both the capabilities of the system as well as improvements to **plusBASIC** commands. As such, the development team always recommends that users keep their system updated.

### Hardware Updates ### 
There are a few methods to update your **Aquarius<sup>+</sup>** hardware to the most current version:
* **Update Via WiFi** - The easiest method is via Wi-fi, [**detailed here**](Wi%E2%80%90Fi), which involves connecting to a wireless network and having the system perform the work for you.
* **Update Via SD Card** - Another method is to [download the firmware](https://github.com/fvdhoef/aquarius-plus/releases).
  * Download the newest version of **aquarius-plus.bin** from the **Releases** page to your Windows, macOS, or Linux system.
  * Copy it to the root of your **Aquarius<sup>+</sup>** SD card.
  * Eject it properly and insert it into the **Aquarius<sup>+</sup>**.
  * On the **Aquarius<sup>+</sup>** type `RUN "esp:settings"` and hit ENTER/RETURN.
    * If this command doesn't work, try `RUN "esp:settings.caq"` (usually unupdated hardware acquired before March 2024).
    * If these commands didn't work, use `RUN "esp:terminal.caq"` (usually unupdated prototype hardware acquired before September 2023).
  * Within the Settings program, type `UPDATE` and hit ENTER/RETURN.
  * The system should perform the update and notify you to turn the **Aquarius<sup>+</sup>** off and on again.
  * Ensure that the new version of the software is indicated at the top of the screen (after the startup screen).
  * Delete the update file by typing `DEL "aquarius-rom.bin"`
* **Temporary OS Updates** - If you need to work with unreleased features of the system software, [follow these instructions](Wi%E2%80%90Fi#soft-updating-the-system-rom) for temporarily updating the system.
* **Temporary plusBASIC Updates** - If you are a developer and need to test new features of **plusBASIC**, you can download the most recent copy of **sysrom.bin** from the [**plusBASIC Latest Release**](http://aquarius.plus/release/) page and copy it into the root of either your SD card or your Emulator disk folder. Note that you will have to MANUALLY remove this file after new system releases are done, otherwise your system will be stuck at that version so long as the **sysrom.bin** file resides in the root.

### Demo Software Updates ###
Many versions of the **Aquarius<sup>+</sup>** came with [**starter software**](https://github.com/fvdhoef/aquarius-plus/tree/master/EndUser/sdcard) to try, either on an SD Card or bundled with an emulator install. But as the **plusBASIC** language evolves, so does the software in that repository. Users are encouraged to regularly download new versions of the [**starter software**](https://github.com/fvdhoef/aquarius-plus/tree/master/EndUser/sdcard) and refresh their SD Cards or their Emulator's AquariusPlusDisk folder. Take care to NOT overwrite any programs you have worked on. Using a folder comparison application like [Beyond Compare](https://www.scootersoftware.com/) can help you to more easily merge two sets of files.

## Summary ##
In this section on **Setting Up the System** we discussed [how to acquire an **Aquarius<sup>+</sup>**](#acquiring-an-aquarius)), including options for both [the emulator](#aquarius-emulator) and [physical hardware](#aquarius-hardware). Next, we covered how to [plug everything in](#plugging-everything-in), followed by how to [update the system](#updating-the-system) both in terms of the [hardware](#hardware-updates) and the [demo software](#demo-software-updates) on the **SD Card**.

In the [**next section**](AquariusPlus-User-Guide%3A-Using-the-System), we'll discuss [how to start using your **Aquarius<sup>+</sup>** system.](AquariusPlus-User-Guide%3A-Using-the-System) to make it do things using **plusBASIC**.

If you want to go to another section, visit the [**Table of Contents**](AquariusPlus-User-Guide#Table-of-Contents).



