# Detailed set-up guide:

## Required Software (Win64):

* [Compiled BHBot.jar](https://github.com/Betalord/BHBot/releases)
* [Chromedriver v2.44](https://chromedriver.storage.googleapis.com/index.html?path=2.44/)
* [Chromium v69](https://commondatastorage.googleapis.com/chromium-browser-snapshots/index.html?prefix=Win_x64/576753/)
 (For other platforms search [this link](http://commondatastorage.googleapis.com/chromium-browser-continuous/index.html) for build number 576753)
* [JRE 8](https://www.oracle.com/technetwork/java/javase/jre8-downloads-2133155.html)
* [Adobe Flash](https://get.adobe.com/flashplayer/)

## Steps:
* After cloning the repository place `BHBot.jar` and `chromedriver.exe` in the BHBot root directory.
* Run `init.bat`. This should open a Chromium window with Bit Heroes on Kongregate.
* The first time you run the bot you will need to allow flash, download and setup the flash installer for Chromium and log in to your account. Afterwords close the bot, you only need to do this once.
* Run `init.bat`, the bot should open the game and enter an idle state. Disable all notifications under settings, as they block the bot from reading resource values. Also disable merchants and optionally disable duplicate uncommon/rare familiar persuading.
* Now you can configure `settings.ini` to your needs.
* Once everything is configured run `bhbot.bat` and the bot should start running. If the game window is obtrusive you can use the `hide` command in console to run it in the background.


# Compiling Guide:
Releases are generally for milestone versions, to get the latest functionality you can clone the project and compile your own BHBot.jar. BHBot is using [Maven](https://maven.apache.org/what-is-maven.html) to manage dependencies and can be compiled with your IDE of choice. We recommend to use [IntelliJ](https://www.jetbrains.com/idea/) as the community edition has built-in support for Maven.

Be aware that while these versions may contain the latest features they are also certainly development builds and will contain their fair share of bugs.

# Common Issues:

## Bot gets stuck at "Game element found. Starting to run bot..."
This is usually caused by having a resolution above 1920x1200, or DPI scaling above 100%.


# Multiple Instances

Note that due to Flash this can be quite resource intensive. Due to the slow nature of energy regeneration if you wish to run multiple accounts on Windows it is more effective to use a Windows cron-like service (E.G [Z-Cron](https://www.z-cron.com/)) to stagger running and stopping multiple accounts, generally you only need to run the bot for 40 minutes to use 8 hours of shards/energy/tokens/tickets regeneration (A little more if there is an event/rare familiar persuading/autoshrine/rune/revive being used.)

To do this you can use one task in z-cron to start the bots batch file, and another batch file with

`taskkill /f /im "chrome.exe"`

`taskkill /f /im "java.exe"`

scheduled to stop the bot.

(Note that Z-cron will need to be ran as admin to reliably kill chrome/java).
