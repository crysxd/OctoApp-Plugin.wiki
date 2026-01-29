If you use OctoApp with a Elegoo Centauri printer, you need to install the Companion plugin on an external device, e.g. a spare Raspberry Pi zero. The plugin will run on this machine and connect over the local network to your printer. 

The Companion Plugin is 100% optional and only required for notifications and Live Activities.

> [!NOTE]  
> It's recommended to use the [Docker installation method](https://github.com/crysxd/OctoApp-Plugin/wiki/Installation-with-Docker) instead of the manual installation listed here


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

## Tips and Tricks

### Finding your Elegoo's IP address
To set up Elegoo Connect, you will need to find the IP address of your Elegoo Centauri  3D printer. Here's how! 

1. Tap the gear icon on your Elegoo Centauri touch display.
2. Tap the "Network" tab at the top of the display.
3. Ensure Wi-Fi is enabled & the printer is connected to your network.
4. The printer's IP address is listed under your connected network.

The format of the IP address is xxx.xxx.xxx.xxx with numbers. Your printer's IP address might look like:

- 192.168.1.15
- 10.0.0.102

If you need to connect your Elegoo Centauri series 3D printer to wifi, follow these steps:

1. Tap the gear icon on your Elegoo Centauri touch display.
2. Tap the "Network" tab at the top of the display.
3. Ensure the Wi-Fi toggle is enabled.
4. Select the name of your Wi-Fi network.
5. Enter your Wi-Fi password.
6. Done 🎉



