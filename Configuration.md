This is the CustomCrates configuration section, in this section we'll run through the config.yml file and what they mean, we'll also run through crate's configuration file and any options that may be applicable in the file.

# config.yml
This is the primary configuration file for CustomCrates this will be where you can modify debug settings and set a different language (if preferred)
## language
This configuration option takes in an enum type. Currently, CustomCrates supports the following languages:
* SPANISH
* ENGLISH
## debug
Setting this to `true` will print debugging statements to the console. CustomCrates will no longer suppress warning or error messages, this setting is specifically useful if you're trying to pinpoint any issues you may encounter with the plugin. When creating a ticket on our Discord server we suggest that you have this option set to `true` and submit logs after enabling this setting and running `/crate reload` in-game

# default.yml(crate file)
### Hello World
Hello World