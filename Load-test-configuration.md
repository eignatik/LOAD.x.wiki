# TO BE DECOMISSIONED

# Configuration types in Load Test application.

There are two types of configuration. 
- Configuration that you can set from web UI
- Configuration using properties file

## Configuration from GUI
Coming soon.. 

## Configuration from properties file
Configuration in this way might be placed in user home folder (in linux or OS X), or in Documents folder in case of Windows OS.

e.g.: `/Users/username/ngload-config/config.properties`

### What kind of properties you can set in config.properties file? 
Properties list:
* `localURL` - this is your localhost web site url that you want to load
* `remoteURL` - remote url that can be obtained from your work station or computer
* `loadHoursDuration`- load duration in hours
* `loadMinutesDuration` - load duration in minutes
* `loadSecondsDuration` - load duration in seconds

*Important notice: you should set up duration correctly. You can't set 61 seconds if you defined any minutes. The same thing about hours and minutes. If you want to run load test with 70 seconds you can set 1 minute and 10 seconds or set ONLY 70 seconds.*

Correct: 12:59:59, 9:45:00

Incorrect: 12:64:00, 10:45:65, 0:23:61, etc

### In case of you don't want to create this folder
If you just want to try ngload in work you can run it with default settings. Default settings is working automatically if ngload can't pick up your custom properties file.

**Default values:**
- will be placed here