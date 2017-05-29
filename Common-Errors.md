### Failed to connect to PM2 daemon

The GUI requires an instance of PM2 running in the background. [PM2](http://pm2.keymetrics.io/) requires [NodeJS](http://nodejs.org). If you get this error, make sure you have both of them installed.
- First, download and install [NodeJS](http://nodejs.org).
- Second, use NPM to download and install [PM2](http://pm2.keymetrics.io/) globally with following command:
~~~~
npm install pm2 -g
~~~~ 
- And finally, make sure that you've started a PM2 instance by running following command:
~~~~
pm2 ping
~~~~

### /usr/lib/x86_64-linux-gnu/libstdc++.so.6: version `GLIBCXX_3.4.20' not found (required by ./gunthy-gui-linux-x64)
#### (Ubuntu only)

Basically, just do the following commands: Firstly, install:

~~~~
sudo apt-get install libstdc++6
~~~~

This should already be installed by default, but try it anyway. If it doesn't solve it, just do the following:

~~~~
sudo add-apt-repository ppa:ubuntu-toolchain-r/test 
sudo apt-get update
sudo apt-get upgrade
sudo apt-get dist-upgrade
~~~~

As taken from:
[https://askubuntu.com/questions/575505/glibcxx-3-4-20-not-found-how-to-fix-this-error](https://askubuntu.com/questions/575505/glibcxx-3-4-20-not-found-how-to-fix-this-error)

### Server port **** already in use

This means that one of the server ports you've configured is already in use by another process. Either stop this other process or change your ports in the configuration file.

### Failed to validate licenses, please check your API keys

Your license could not be validated by the license server, please make sure you've entered your API key correctly. If you cannot solve the issue and are convinced this is wrong, please contact Sjakil.

### Could not find configuration file "./gui-config.json" (, it most likely contains invalid JSON)

There was a problem loading the configuration file. It is either missing or contains a character that interferes with the JSON structure. You can use [JSONLint](https://jsonlint.com/) to verify your JSON configuration.

### Couldn't find gunbot executable ("./gunthy-xxxxxx")

The GUI requires the Gunbot executables to be presented in your Gunbot directory. It does not work with the NodeJS (.js) version. It will detect the current operating system and look for the applicable executable.

### Couldn't load web server directory ("./gui")

This means the directory containing the web server files could not be located in your current working directory. Please make sure it is in place. You can always [download](https://github.com/Sjakil/gunthy-gui/releases) the files again.

### Error getting chart data / trade history / exchange balances (for kraken, poloniex, bittrex)

An error occured retrieving data from an exchange API. Most of the time these cannot be avoided. Keep an eye out for error number "403", this means something went wrong during authentication with the exchange, indicating there might be a problem with your key / secret. 