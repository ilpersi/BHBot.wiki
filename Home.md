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
* Start `chromedriver.exe` then run `init.bat`. This should open a Chromium window with Bit Heroes on Kongregate.
* The first time you run the bot you will need to allow flash, download and setup the flash installer for Chromium and log in to your account. Afterwords close the bot, you only need to do this once.
* Run `init.bat`, the bot should open a window with the game centered. Disable all notifications under settings, as they block the bot from reading resource values. Also disable merchants and optionally disable duplicate uncommon/rare familiar persuading.
* Now you can configure `settings.ini` to your needs.
* Once everything is configured run `bhbot.bat` and the bot should start running. If the game window is obtrusive you can use the `hide` command in console to run it in the background.


# Compiling Guide:
Releases are generally for milestone versions, to get the latest functionality you can clone the project and compile your own BHBot.jar file using the [Eclipse IDE](https://www.eclipse.org/downloads/download.php?file=/technology/epp/downloads/release/2018-12/R/eclipse-java-2018-12-R-win32-x86_64.zip). The repository contains all the project files/dependencies Eclipse needs so you can import the folder and compile yourself with ease.

# Common Issues:

## Bot gets stuck at "Game element found. Starting to run bot..."
This is usually caused by having a resolution above 1920x1200, or DPI scaling above 100%.


# Multiple Instances

If you want to run multiple instances of bot in parallel, then you'll probably need to run multiple instances of
chromedriver. That can be done, but needs some adjustments. First of all, you'll need to run your
chromedriver like this:
`chromedriver.exe --port=9550`
(in case you want your chromedriver to run on port 9550). The next chromedriver instance will run e.g. on port 9551,
so we'll run it like this: `chromedriver.exe --port=9551`.
You will  need to run the chromedrivers in separate folders as they create a chrome_profile settings folder in the current directory.
Now, in order to tell the bot to connect to chromedriver on one of these ports, you'll need to run it like this:
`bhbot.jar chromedriveraddress 127.0.0.1:9550`. This will make sure that the bot will connect to the first chromedriver instance.
The second bot instance should be run like this:
`bhbot.jar chromedriveraddress 127.0.0.1:9551`. This should make two bots run in parallel without disturbing each other.

Note that due to Flash this can be quiet resource intensive. Due to the slow nature of energy regeneration if you wish to run multiple accounts on Windows it is more effective to use a cron-like service (E.G [Z-Cron](https://www.z-cron.com/)) to stagger running and stopping multiple accounts, generally you only need to run the bot for 30 minutes to use 8 hours of shards/energy/tokens/tickets regeneration (a little more if you are bribing rare familiars, and using autoRevive/autoShrine).

To do this you can use one task in z-cron to start the bots batch file, and another batch file with

`taskkill /f /im "chrome.exe"`

`taskkill /f /im "java.exe"`

scheduled to stop the bot.

(Note that Z-cron will need to be ran as admin to reliably kill chrome/java).

# An example Linux setup (depreciated)

This feature is no longer supported and I cannot guarantee it will stay working with future updates. If you want to try it you can find the files [here](https://github.com/Betalord/BHBot/files/2847321/BHBot_Linux.zip).

Here I give an example setup of the bot (and web interface) for Linux. Note that web interface is possible only when BHBot runs
in Linux, since it injects commands to `screen`, with which bot should be ran.

Lets see a typical folder structure:

* `/home/betalord/bhbot` root folder for the BHBot. This is where you put your bhbot.jar file, chromedriver, settings.ini, runbot file
(find it under [web/linux scripts](https://github.com/Betalord/BHBot/tree/master/web/linux%20scripts)), and the rest of the base files.
* `/home/betalord/bhbot/webserver` root folder for web interface. Here you need to put most of the files from
[web/linux scripts](https://github.com/Betalord/BHBot/tree/master/web/linux%20scripts) (all files except for `runbot`).
* `/home/betalord/bhbot/webserver/webroot` here goes contents of
[web/](https://github.com/Betalord/BHBot/tree/master/web/) (except for `linux_scripts` folder).
* `/home/betalord/bhbot/webserver/webroot/srv_bin` here you put the HTTPServer class files (and all the rest of class files that
compiling the HTTPServer produces, like `Misc` and `FletcherChecksum` classes).
* `/home/betalord/bhbot/marvin` here goes the marvin library files.
* `/home/betalord/bhbot/cues` here goes the cues (image files).
* `/home/betalord/bhbot/plans` here goes the plans files.

In order to run BHBot, you need to run it as following (or else web server won't be able to inject commands):

`screen -d -m -S bhbot`

If you need to access bot console, use the following command:

`screen -r bhbot`

You'll need to run chromedriver and HTTPServer (see
[web/linux scripts](https://github.com/Betalord/BHBot/tree/master/web/linux%20scripts) on how to run it).
