# Pushover documentation

## What is Pushover?
In short, Pushover is a service to receive instant push notifications on your phone or tablet from a variety of sources.

## How do I use Pushover with BHBot?
To get started:
1. Install the [client app](https://pushover.net/clients) on your iPhone/iPad/iPod Touch or Android device, or register your [Desktop](https://pushover.net/clients/desktop) browser.
2. Launch the client and it will walk you through creating a Pushover account and registering your device with their servers.
3. You'll get a new User Key e-mailed to you (which that is also available in the Pushover [dashboard](https://pushover.net/dashboard) or through the Settings menu of the Pushover client app on your device). Your User Key is a randomly generated identifier which allows BHBot to send Pushover notifications to your devices. You have to use this key in the settings.ini **_poUserToken_** parameter.
4. Create a new [application](https://pushover.net/apps) from [here](https://pushover.net/apps/build) and once you are done get the API Token/Key for it and use it in the settings.ini **_poAppToken_** parameter.

## Is Pushover free?
Short answer: NO.

Long answer: after a 7-day free trial, it costs $4.99 USD once, per-platform (iOS, Android, Desktop). For better details please refer to the [official Pushover documentation](https://pushover.net/faq#overview-fees).

Please note that the BHBot development team is not in anyway related or affiliated with the Pushover one and that the Pushover integration is an optional feature.

## What can be notified with Pushover
The following settings.ini parameters are available to manage the Pushover integration
* `enablePushover` 1 to enable the Pushover integration, 0 to disable it
* `poAppToken` Pushover APP_TOKEN
* `poUserToken` Pushover USER_TOKEN
* `poNotifyCrash` 1 to be notified about crashes, 0 to disable crash notifications
* `poNotifyErrors` 1 to be notified about errors, 0 to disable errors notifications
* `poNotifyAlive` Keep alive notification to be triggered every n hours, set to 0 to disable keep alive notifications
* `poNotifyPM` 1 to be notified about PM, 0 to disable PM notifications
* `poNotifyBribe` 1 to be notified of bribe attempts, 0 to disable bribe notifications
