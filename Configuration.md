# Config file

To configure the bot, you will need to locate the file `config_template.json` and, optionally, rename it as `config.json`.
The code will automatically check the existance of the file `config.json`, and use it as your main config file.

## Config fields

### Main parameters

The main parameter you will need to edit for a correct setup of the bot are:

**Fields**
1. "token" -> This is the token of your discord developer application.
2. "guildId" -> This is your server id, so that the bot will automatically leave any other guild it will be added into.

### Role assigner

This module will add a role to someone, everytime they join the server

**Fields**
1. "userRole" -> This will need to be the id of the role you want to automatically assigned.

### User count

This module is a counter of how many users are in your discord, not counting bots.

**Fields**
1. "checkEveryMinutes" -> This NEEDS to be a number, and indicates the update treshold of the channel. Please leave it as a high number (like 10) so that the discord API does not get mad at you for updating a channel to quickly
2. "channelId" -> This will be the id of the channel the bot will edit.
3. "channelName" -> This will be the name of the channel. Keep in mind that the `{0}` variable will be replaced with the number of users in your server.