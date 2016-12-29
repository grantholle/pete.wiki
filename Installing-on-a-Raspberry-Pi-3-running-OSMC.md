The assumptions for this guide are you already have OSMC installed and running on a Pi and have SSH enabled. You also ought to have an external USB hard drive since you'll be downloading lots of large files. We are installing this on a Pi 3.

### Let's Begin!

Pete utilizes [The Movie DB](https://www.themoviedb.org/) to track what you want to watch. This way no matter where you are, you can "queue" things to download. You should create an account and add things to your TV and Movie Watchlists. After signing up, let's get an API key following these steps:

1. On your account page, to to API and follow the link to request a new API key.
2. Follow the link for the "Developer" key type.
3. Accept the terms.
4. This will open a form to fill out to obtain a key.
  - Application Name: anything you want, but probably something like "Pete"
  - Application URL: http://localhost
  - Summary: whatever you want, but it has a minimum character validation, so something like: "Pulls my watchlist information (tv and movies) and automatically downloads them."
  - Continue to fill out other personal information
5. Submit the form.

If all goes well, you should be brought back to the API page on your account. Pete needs the "API Key (v3 auth)" later during configuration, so keep that handy.

If you're the kind of person that likes to know what's getting downloaded and what's finished without manually checking Transmission, you can use [Pushbullet](https://www.pushbullet.com/). This is optional. Set up an account on Pushbullet, download the app or use a web browser extension. If you don't want to be notified when something is started or finished after setting this part up, you can configure Pete to not notify you for either starting or finishing a download.

After account creation, go to Settings > Account and Create Access Token. Keep this token handy for later.

#### Now for the actual Pi installation.

1. **Install Transmission.** Do this by going to the App Store and installing Transmission, or if you're using SSH you can install it with `sudo apt-get install armv7-transmission-app-osmc`.

2. **Install Node.** Pete is written in Node and can be installed with Node's package manager [npm](https://www.npmjs.com/). To do this, we need to find the right version for the Pi. If you head to [Node's distribution site](https://nodejs.org/dist/), we can see all the versions of Node ever released. We want the latest version, which is in the [7's](https://nodejs.org/dist/latest-v7.x/) currently (changes very frequently). Pi 3's architecture is arm7. Following the commands below will install Node for the Pi:
```
cd ~
wget https://nodejs.org/dist/latest-v7.x/node-v7.3.0-linux-armv7l.tar.gz
tar -xvf node-v7.3.0-linux-armv7l.tar.gz
cd node-v7.3.0-linux-armv7l
sudo cp -R * /usr/local/
```

3. **Install Pete.** There are two ways to download Pete. You can clone the [repository](https://github.com/grantholle/pete) or install it through npm. One is not necessarily better than the other, so I'll cover both ways. Either way you will be able to use `pete [command]` from the cli. Cloning the repo is a bit more involved, while using npm is just one command. If you're going the git way, make sure you have git installed (`git --version`). If you don't get a version, simply `sudo apt-get install git`.
```
// Installing via git
cd ~
git clone https://github.com/grantholle/pete.git
cd pete
git checkout master
npm i --verbose
sudo npm link

// Installing via npm
npm i -g pete --verbose
```

#### Setup and Configuration

After installation we can configure our settings and let Pete make our lives so much easier!

1. **Run the installation process.** Run `pete install`. It will run through a few questions asking your preference about paths, quality, and your TMdb and Pushbullet API tokens to name a few. This process is straight-forward. One important thing is to authenticate your TMdb app that you created so it can access your watchlists.

2. **Setup your TV shows.** Run `pete tv-setup`. If you have shows in your TV watchlist it will pull the show details and ask about what season/episode to start downloading and what quality you want. (720p or HDTV) If you don't run this process, Pete starts downloading at the latest/most recent season, episode 1, and HDTV quality.

3. **Add the service file.** Run `sudo pete add-service-file`. This adds a service file that starts Pete on boot to check your watchlists for new items. Reload the daemon files with `sudo systemctl daemon-reload`, then start Pete's daemon with `sudo systemctl start pete`.

4. **Configure Transmission.** Stop Transmission with `sudo systemctl stop transmission`. Edit the Transmission settings file with `nano ~/.config/transmission-daemon/settings.json`. Change `"script-torrent-done-enabled": true` and `"script-torrent-done-filename": "/usr/local/lib/node_modules/pete/scripts/download-finished.js"`. There are maybe other things that you want to change, such as ratio limit or incomplete-dir. Those are personal preferences of which Pete is not concerned. Once you're finished configuring, restart the Transmission daemon with `sudo systemctl start transmission`.

And **that's it**! No copy-paste bash scripts, no crons, just simple cli commands. You can check to see if the Pete daemon is running with `service pete status`. It should give you an `active (running)` status. Your TV watchlist is checked every hour, while your movie watchlist is checked every 13 minutes. You can also manually check your watchlists with `pete tv` or `pete movies`.

If you need support, just open a [Github issue](https://github.com/grantholle/pete/issues/new). Be sure to include Pete's log file found at `~/.config/pete/pete.log`. You may also find other useful information on the [repo's](https://github.com/grantholle/pete) readme that I didn't discuss here. If you use Pete, let me know about your experience and how to improve it!

Keep in mind the risks of downloading copyrighted material.
