If you use Klipper you can also install the Companion plugin on an external device, e.g. a spare Raspberry Pi zero. The plugin will run on this machine and connect over the local network to your printer. This setup can be handy if your printer has e.g. limited CPU performance like the Creality K1/K2 machines.

> [!NOTE]  
> It's recommended to use the [Docker installation method](https://github.com/crysxd/OctoApp-Plugin/wiki/Installation-with-Docker) instead of the manual installation listed here

1. Prepare the Raspberry
- Open an SSH connection (learn more [here](https://docs.vorondesign.com/build/software/ssh.html))
- Run `sudo apt-get update`

2. Install OctoApp
- Run `cd ~`
- Run `git clone https://github.com/crysxd/OctoApp-Plugin octoapp`
- Run `cd octoapp`
- Run `./install.sh -companion`
- The installation is now started, follow the prompts on screen
