Certain things need to be done before Pete can be installed. After doing these steps using Pete is very hands-off.

### Git

While this step is optional, it is the preferred method of installation. [Install git](http://lmgtfy.com/?q=install+git) on your current platform.

### themoviedb.org

Before we start the process of installing Pete, we need to set up a couple things. Pete uses [themoviedb.org](https://www.themoviedb.org/ "TMdb") TV and Movie watchlists to know what to download. Go there and create an account. Start adding stuff to your watchlists that you want to download.

Next we need to get an API key to access your watchlists and other information about TV shows and movies.

1. On your account page, go to API and follow the link to request a new API key.
2. Follow the link for the "Developer" key type.
3. Accept the terms.
4. This will open a form to fill out to obtain a key.
  - Application Name: anything you want, but probably something like "Pete"
  - Application URL: http://localhost
  - Summary: whatever you want, but it has a minimum character validation, so something like: "Pulls my watchlist information (tv and movies) and automatically downloads them."
  - Continue to fill out other personal information
5. Submit the form.

If all goes well, you should be brought back to the API page on your account. Pete needs the "API Key (v3 auth)" later during configuration, so keep that handy.

### Pushbullet

This is another optional step. Pete can also tell you when it starts and finishes downloading something. This is handled through [Pushbullet](https://www.pushbullet.com/). Set up an account on Pushbullet, download the app or use a web browser extension. If you don't want to be notified when something is started or finished, ignore this step.

After account creation, go to Settings > Account and Create Access Token. Keep this token handy when we're configuring Pete.

### Transmission

If you're using OSMC, then install [Transmission](https://transmissionbt.com/) through its app store. Otherwise, install it by whatever means is appropriate for your OS. The important takeaway for this step is to make sure Remote RPC is on and you know the url (likely localhost), the username, and password for the remote user to give to Pete during configuration.

Manual installation of Transmission if you don't want to use the app store:

```bash
sudo apt-get install armv7-transmission-app-osmc
```

### Node

Now you need to install Node. If you're using OSMC on a Pi, installing Node depends on which Pi version you're using because of the different architecture. There are a couple ways to get Node installed. I followed the steps written by [Conall Laverty](https://blog.wia.io/installing-node-js-v4-0-0-on-a-raspberry-pi), which have been summarized below.

You can also install it with a simple `apt-get install nodejs`, which is easier than the process described below. You first need to add a new package repository from NodeSource, then run the install command.

```bash
curl -sL https://deb.nodesource.com/setup_8.x | sudo -E bash -
sudo apt install nodejs
```

At the time of writing this, Node 6.8 is the latest. Versions come out rather quickly so it won't take much time for this to become outdated. Pete will likely work with Node 4+ (untested, but an assumption), but was developed using version 6.4, so it's wise to use something in the 6+'s.

```bash
wget https://nodejs.org/dist/v6.8.1/node-v6.8.1-linux-armv7l.tar.gz
tar -xvf node-v6.8.1-linux-armv7l.tar.gz
cd node-v6.8.1-linux-armv7l
sudo cp -R * /usr/local/node
```

To check Node.js is properly installed and you have the right version, run the command `node -v`