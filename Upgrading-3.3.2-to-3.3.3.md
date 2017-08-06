I want to highlight a few things when it comes to upgrading the GUI from version 0.95 to version 0.96. Gunbot version 3.3.3 has brought many changes, allow me to explain how the GUI handles them.

## Single instance vs. multiples instances

Since the gunbot no longers spawns multiple instances, there is now a circular button available up top which starts/stops the gunbot. The switches per individual pair no longer control an instance of the gunbot as before, but now add/remove the particular pair to/from the gunbot configuration file.

Please note that the gunbot won't start if you have disabled every pair in the GUI, it needs at least one pair. Also, when the gunbot is running and you disable the only pair that is enabled, the gunbot will shut down.

In the example below, the gunbot is turned off, but the only pair visible is enabled (present in the gunbot configuration).

![](https://gunthygui.com/img/examples/0.96/start_stop.jpg)

## Configuration structure

As you are probably aware, gunbot version 3.3.3 has introduced a new configuration structure. This means there is now only one file that needs to be configured. Version 0.96 of the GUI introduces easy to use editors to handle changes in your configuration. It allows you to add/remove settings as well as change their name, value and type.

Value types:
* **a-Z** - String value, accepts any string value.
* **0-9** - Number value, accepts only numeric values.
* **Y/N** - Boolean value, accepts yes/no.

![](https://gunthygui.com/img/examples/0.96/bot_configuration.jpg)

## Adding new pairs

Another thing that has changed since gunbot version 3.3.3 is the way it handles pair names. It now uses the orignal pair name used by the exchanges. The GUI allows you to add any of them in a simple way. Use the filter to look for specific pairs (comma seperation supported).

Not all pairs have been tested, please report any bugs that you find.

![](https://gunthygui.com/img/examples/0.96/add_new_pairs.jpg)

## Restart PM2

This might not be required, but if you run into problems starting the gunbot (not the GUI), restart PM2 once by using the commands below (**be aware**: this will stop any bots managed by PM2).

    pm2 kill
    pm2 ping

## Known issues

At the time of writing, the reporting of gunbot buy/sell targets and errors is broken. This is due to the fact that the log output from the gunbot has changed. This will be fixed as soon as possible.