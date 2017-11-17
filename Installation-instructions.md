First do the steps found on the [preparation page](https://github.com/grantholle/pete/wiki/Preparation).

My preferred method would be to clone this repo and link it as a global module. It could also be installed as a global npm module. After installing it, you will have the command `pete`.

## Install Pete

Using npm:
```
npm i -g pete
pete --version
```

Using this repo:
```
# Go to a directory you'll remember, like home
cd ~
git clone https://github.com/grantholle/pete.git
cd pete
npm link
pete --version
```

## Run the installation command

```
pete i
```

Answer all the questions about paths, qualities and api keys. There will be TMdb authentication step. First enter your key, then visit the website to authenticate the app you created. After it has been authenticated, continue the installation.

You can run the install command any time after the initial installation to change the settings of certain areas or all.

You can also edit the configuration file directly by going to `[installation path]/.config/config.json`. If you edit this file directly or make updates with the CLI, make sure to restart the daemon (if you're using it).