If you use OctoApp with a Elegoo Centauri printer, you need to install the Companion plugin on an external device, e.g. a spare Raspberry Pi zero. The plugin will run on this machine and connect over the local network to your printer. 

The Companion Plugin is 100% optional and only required for notifications and Live Activities.

> [!NOTE]  
> Support for Elegoo Centauri was added with OctoApp 3.0

1. Prepare the Raspberry
- Open an SSH connection (learn more [here](https://docs.vorondesign.com/build/software/ssh.html))
- Run `sudo apt-get update`

2. Install OctoApp
- Run `cd ~`
- Run `git clone https://github.com/crysxd/OctoApp-Plugin octoapp`
- Run `cd octoapp`
- Run `./install.sh -elegoo`
- The installation is now started, follow the prompts on screen

The app will automatically detect the plugin and register itself for notifications

## Updating the plugin
- Open an SSH connection (learn more [here](https://docs.vorondesign.com/build/software/ssh.html))
- Run `cd ~/octoapp`
- Run `./update.sh`

## Uninstalling the plugin
- Open an SSH connection (learn more [here](https://docs.vorondesign.com/build/software/ssh.html))
- Run `cd ~/octoapp`
- Run `./uninstall.sh`
