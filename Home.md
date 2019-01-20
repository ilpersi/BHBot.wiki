# Detailed set-up guide:

## Required Software (Win64):

* [Compiled BHBot.jar](https://github.com/Betalord/BHBot/releases)
* [Chromedriver](http://chromedriver.chromium.org/downloads)
* [Chromium v69](https://commondatastorage.googleapis.com/chromium-browser-snapshots/index.html?prefix=Win_x64/576753/)
 (For other platforms search [this link](http://commondatastorage.googleapis.com/chromium-browser-continuous/index.html) for build number 576753)
* [JRE 8](https://www.oracle.com/technetwork/java/javase/jre8-downloads-2133155.html)
* [Adobe Flash](https://get.adobe.com/flashplayer/)

## Steps:
* After cloning the repository place BHBot.jar and chromedriver.exe in the BHBot root directory.
* Start chromedriver then run init.bat. This should open a Chromium window and Bit Heroes on Kongregate.
* The first time you run the bot you will need to allow flash and log in to your account, then restart the bot, you only need to do this once.
* Run init.bat again and disable all notifications under settings, as they block the bot from reading resource values. Also disable merchants and optionally disable duplicate uncommon/rare familiar persuading.
* Configure the settings.ini to your needs.
* Once everything is configured run BHBot.bat and the bot should start running. If the game window is obtrusive you can use the 'hide' command in console to run it in the background.


# Compiling Guide:
Releases are generally for milestone versions, to get the latest functionality you can clone the project and compile your own BHBot.jar file using the [Eclipse IDE](https://www.eclipse.org/downloads/download.php?file=/technology/epp/downloads/release/2018-12/R/eclipse-java-2018-12-R-win32-x86_64.zip). The repository contains all the project files Eclipse needs so you can import the folder and compile yourself in 2 clicks.

