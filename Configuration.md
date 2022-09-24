## Config file

To configure the bot, you will need to locate the file `config_template.json` and, optionally, rename it as `config.json`.
The code will automatically check the existance of the file `config.json`, and use it as your main config file.

## Config fields

The main parameter you will need to edit for a correct setup of the bot are:

1. "token" -> This is the token of your discord developer application.
2. "guildId" -> This is your server id, so that the bot will automatically leave any other guild it will be added into.