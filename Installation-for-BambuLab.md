If you use OctoApp with a BambuLab printer, you need to install the Companion plugin on an external device, e.g. a spare Raspberry Pi zero. The plugin will run on this machine and connect over the local network to your printer. 

The Companion Plugin is 100% optional and only required for notifications and Live Activities.

> [!TIP]  
> You can also run the OctoApp Companion [via Docker Compose](https://github.com/crysxd/OctoApp-Plugin/wiki/Installation-with-docker) and skip the manual installation below

> [!NOTE]  
> The RTSP webcams of the X and H series as well as the P2S are not supported in the app, but for OctoApp on Android you can use [this workaround](https://github.com/crysxd/OctoApp-Plugin/wiki/Webcam-configuration#bambu-lab-x-h-and-p2-android-only) when configuring the Companion via Docker

1. Prepare the Raspberry
- Open an SSH connection (learn more [here](https://docs.vorondesign.com/build/software/ssh.html))
- Run `sudo apt-get update`

2. Install OctoApp
- Run `cd ~`
- Run `git clone https://github.com/crysxd/OctoApp-Plugin octoapp`
- Run `cd octoapp`
- Run `./install.sh -bambu`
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


## Tips and tricks

### Finding your Access Code
#### X1 series

- Use the touch screen on your X1 Carbon or X1E to open the printer settings.
  - The settings icon is an octagon with a black dot in the middle.
- Select the "General" tab at the top of the settings page.
- Look for the text that says "Access Code"

#### P1 Series

- Use the screen on your P1P or P1s to open the printer settings.
  - The settings icon is an octagon with a black dot in the middle.
- Select the WLAN option in the settings menu.
- At the bottom, you will find the Access Code.

#### A1 Series

- Use the screen on your A1 or A1 Mini to open the printer settings.
- Press the down arrow on the settings list until you see "LAN Only Mode" and tap it.
- Write down or take a picture of the Access Code.


### Finding your Serial Number
Please refer to the [official Bambu Lab documentation](https://wiki.bambulab.com/en/general/find-sn)

### Finding your Bambu Lab printer's IP address
#### X1 series

- Use the touch screen on your X1 Carbon or X1E to open the printer settings.
  - The settings icon is an octagon with a black dot in the middle.
- Select the "Network" tab at the top of the settings page.
- Look for the text that says "IP"

#### P1 Series

- Use the screen on your P1P or P1s to open the printer settings.
  - The settings icon is an octagon with a black dot in the middle.
- Select the WLAN option in the settings menu.
- Look for the text that says "IP"

#### A1 Series
- Use the screen on your A1 or A1 Mini to open the printer settings.
- Press the down arrow on the settings list until you see "LAN Only Mode" and tap it.
- Look for the text that says "IP"