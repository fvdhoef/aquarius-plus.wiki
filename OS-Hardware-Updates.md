# Overview
**IN DEVELOPMENT**

The **Aquarius<sup>+</sup>** development team has worked to ensure updating your system is as easy as possible. Keeping your **Aquarius<sup>+</sup>** Operating System updated ensures that you're getting the most out of your experience with the system, as bug fixes, system improvements, and other enhancements are made. The steps below will guide you through the process of performing a System update.

## OS Version
Make sure your **Aquarius<sup>+</sup>** is turned on and waiting on the `Copyright (c) 1982 by Microsoft Inc. S3` screen. If it is not, turn it off for 5 seconds, then back on, and then press the `ENTER/RETURN` key to get to the `Copyright` screen. Now perform the following steps:
1. Press and **hold** the `CTRL` key.
2. Press the `TAB` key, and then let go of both keys.

(In the future, we'll refer to this as pressing `CTRL+TAB`.)

**Did a screen with white letters appear with the name Aquarius<sup>+</sup> at the top left and the current date and time at the top right?**
* [Yes!](#Overlay-WiFi)
* [Yes, but the date and/or time are not correct.](#Overlay-No-WiFi)
* [No.](#Settings)

Click on your answer above.

***
## Overlay WiFi
Great! It appears that your **Aquarius<sup>+</sup>** is connected to WiFi and set to the proper Time Zone.

Now that your **Overlay settings** menu is up, perform the following steps to update your **Aquarius<sup>+</sup>** firmware:
1. Use the `CRSR-DOWN` and `CRSR-UP` (cursor) keys to move the highlighted selection to `ESP settings     >`, then press the `ENTER` key.
2. On the `< ESP settings` page, use the `CRSR-DOWN` and `CRSR-UP` keys to move the highlighted selection to `System update from GitHub     >` then press the `ENTER` key.
3. The system will ask you either to specify a version or press `ENTER` to update to the newest version. Press `ENTER` to update to the newest version.
4. Your **Aquarius<sup>+</sup>** should begin the download and installation process. When it's done, it will ask you to press `ENTER` again to reboot the system. Press `ENTER` to reboot the system.

**Did your system restart as expected, or did something else happen?**
* [Yes!](#Done)
* [No, the system reported an error contacting GitHub or downloading the update](#Overlay-No-WiFi)
* [No. Something else went wrong.](#OS-Version)

Click on your answer above.

***

## Overlay No WiFi
Let's check to see if your **Aquarius<sup>+</sup>** is connected to a WiFi network. This is required to update from GitHub. Please perform the following steps:
1. Use the `CRSR-DOWN` and `CRSR-UP` (cursor) keys to move the highlighted selection to `ESP settings     >`, then press the `ENTER` key.
2. On the `< ESP settings` page, use the `CRSR-DOWN` and `CRSR-UP` keys to move the highlighted selection to `WiFi     >` then press the `ENTER` key.
3. On the `< WiFi` page, ensure that the top item shows `WiFi      on`. If it is `off` press `ENTER`, otherwise go to the next step.
4. Use the `CRSR-DOWN` and `CRSR-UP` keys to move the highlighted selection to your network name in the `Other networks` section then press the `ENTER` key.
5. If your network requires a password, type it in and then press `ENTER`. Your network should show as the `Connected network`. If it does not connect, repeat this step to ensure you've entered the password correctly.
6. On the `< WiFi page`, press the `ESC` key to go back to the `< ESP settings` page.
7. Use the `CRSR-DOWN` and `CRSR-UP` keys to move the highlighted selection to the `Time Zone: xxx/xxx    >` section then press the `ENTER` key.
8. From the list, use the `CRSR-DOWN` and `CRSR-UP` keys to move to your continent, then press the `ENTER` key.
9. From the list, use the `CRSR-DOWN` and `CRSR-UP` keys to move to your specific time zone, then press the `ENTER` key.
6. On the `< WiFi` page, press the `ESC` key two or three times until the **Overlay settings** screen goes away.

**Were you able to connect to your WiFi network, set your Time Zone, and get back to the `Copyright` screen?**
* [Yes.](#Overlay-WiFi)
* [No.](#Overlay-No-WiFi) (you will be re-trying this section)

Click on your answer above.

***

## Done

Congratulations! Your **Aquarius<sup>+</sup>** has been updated to the newest version of the OS.

Be sure to perform this process whenever a new version is announced, or when you have not used your **Aquarius<sup>+</sup>** in more than a month.
