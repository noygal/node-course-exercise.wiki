You'll need node and git installed properly on you pc.

## Linux

+ Uninstall via package manager:
    ```
    apt-get remove nodejs
    ```
    or
    [drop the hammer](http://stackoverflow.com/questions/5650169/uninstall-node-js-using-linux-command-line)

+ Install [nvm](https://github.com/creationix/nvm)
+ nvm usage

    ```
    nvm install latest
    nvm use latest 
    ```
    Note: you must run `nvm use latest` every time you start your terminal 

## Mac

If you install node via [brew](http://brew.sh/) or [nvm](https://github.com/creationix/nvm), then you are ready to go, if you install the binaries then [uninstall](http://stackoverflow.com/questions/9044788/how-do-i-uninstall-nodejs-installed-from-pkg-mac-os-x)

+ Install [brew](http://brew.sh/)

    ```
    ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
    ```
+ Install [nvm](https://github.com/creationix/nvm)

    ```
    brew update && brew install nvm
    ```
+ nvm usage

    ```
    nvm install latest
    nvm use latest 
    ```
    Note: you must run `nvm use latest` every time you start your terminal 

## Windows

If you insist to work with windows there are couple of options to install node:
+ [Chocolatey](https://chocolatey.org/) sounds delicious - cli tool for installing windows apps/cli tools, install git and node with it.
+ [nvm-windows](https://github.com/coreybutler/nvm-windows), I would still recommend [Chocolatey](https://chocolatey.org/) for git install with this option.

I think that currently the best option for working with node in windows environment is with [virtual-box](https://www.virtualbox.org/) that has a linux installed on it, I recommend [ElementaryOS](https://elementary.io/), it simple, fast and beautiful. If you want to still use windows based IDE you'll need to [share folders](https://www.virtualbox.org/manual/ch04.html#sharedfolders) between the guest and host. 
