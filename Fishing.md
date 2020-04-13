The ability to use fishing bait is available thanks to the [Bit-Heroes-Fishing-Bot](https://github.com/tiemonl/Bit-Heroes-Fishing-Bot) by [tiemonl](https://github.com/tiemonl), if you like it let him know.

He was kind enough to reconfigure the fishing bot to be run directly by BHBot, to do so place [bh-fisher.jar](https://github.com/tiemonl/Bit-Heroes-Fishing-Bot/releases) in the root directory and make sure you have these lines in your settings file:

* Fishing enabled by adding `f` in `activiesEnabled`
* Decide how many bais you want to use using the `baitAmount` setting
* Decide if you want to be ported back in your guild hal once you've finised with the `enterGuildHal` configuration

Currently the bot will attempt to fish every 6 hours using the selected bait amount, note that using the mouse while the fishing bot is active will cause errors.