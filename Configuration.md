# Config file

To configure the bot, you will need to locate the file `config_template.json` and, optionally, rename it as `config.json`.  
The code will automatically check the existance of the file `config.json`, and use it as your main config file.
***
## Config fields

### _Main parameters_

The main parameter you will need to edit for a correct setup of the bot are:

**Fields**
* "token" 
> This is the token of your discord developer application.
* "guildId"
> This is your server id, so that the bot will automatically leave any other guild it will be added into.

### _Role assigner_

This module will add a role to someone, everytime they join the server

**Fields**
* "userRole"
> This will need to be the id of the role you want to automatically assigned.

### _User count_

This module is a counter of how many users are in your discord, not counting bots.

**Fields**
* "checkEveryMinutes"
> This NEEDS to be a number, and indicates the update treshold of the channel. Please leave it as a high number (like 10) so that the discord API does not get mad at you for updating a channel to quickly
* "channelId"
> This will be the id of the channel the bot will edit.
* "channelName"
> This will be the name of the channel. Keep in mind that the `{0}` variable will be replaced with the number of users in your server.

### _User reactions_

This module is a reaction roles system to let your server's users assign themself roles of any kind.

### _Word filter_

This is a **WIP** module that will filter and remove any of the words present in this free [WordList](https://raw.githubusercontent.com/turalus/encycloDB/master/Dirty%20Words/DirtyWords.json) on github.

### _Nicknames_

This **WIP** module, will replace the name of any user with your configured prefix + nickname, depending on the role they have.

* "roles.ROLE_ID_HERE"
> You will need to replace the ROLE_ID_HERE field, with your role id that the bot will check if a user have or not.
* "roles.PREFIX_HERE"
> Replace the PREFIX_HERE field with the prefix you want to be associated with the role of your choice.

### _Logger module_

This module is strictly made for **ADMINISTRATION** purposes.
This will log any [event](https://discord.js.org/#/docs/discord.js/v13/typedef/Events) received from the discord APIs.
* "channelId"
> Put the channel id where you want all the server's logs.
* Enable / Disable any event you want in that channel by changing the value from _true_ to _false_ accordingly.

### _Database_
The bot uses **SQLite3**, so you will only need to choose the file name you want to use.

### _Status module_
This will change the current status of the bot's account

* "message"
> This will be the message shown under the bot's nickname.
* "type"
> This will be the type of activity shown on the bot's account. Check all the available [flags](https://discord.js.org/#/docs/discord.js/v13/class/ActivityFlags?scrollTo=s-FLAGS)
* "url"
> This will work only if the bot has the FLAG type on "STREAMING". This will show a button where you can click on, and be redirected to the url of your choice.

***
## Twitch integration

With this twitch APIs integration, you will be able to check if a user is live or not, and send messages in a specific channel with a tag or not.  
Remember that you need to create a twitch application from [here](https://dev.twitch.tv/console/apps) first.  
**Never show your Client ID or Client Secret to anyone you don't trust (with your own life LMAO)**

### _Main paramaters_
* "clientId"
> To get this value you will need to create a twitch application and this corresponds to the "Client ID" field on the tiwtch developers website.
* "clientSecret"
> To get this value you will need to create a twitch application and this corresponds to the "Client Secret" field on the tiwtch developers website.  
Keep in mind that you wont be able to recover the secret once the twitch developers website is closed.

### _Configuration_
* "checkEveryMinutes"
> This NEEDS to be a number, and indicates the check treshold of every twitch channel. Keep in mind that more twitch channels you are checking, the higher this configuration will need to be, or the twitch APIs will block your web requests.
* "discordChannelId"
> This will be the text channel id where the notifications will be sent.
* "tagRole"
> Putting a role id here, will let the bot tag that role, if told to do so, every time a user goes live.
* "channelNames.name"
> This will be the twitch channel name that you want to check every TOT. minutes.
* "channelNames.tag"
> This value will tell the bot if you want to tag the role you choose, every time this channel goes live.
* "defaultMessage"
> This is the message that will be sent on the configured channel, right before the embed showing all the data of the channel's live stream.
