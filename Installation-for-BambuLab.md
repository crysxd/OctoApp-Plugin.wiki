If you use OctoApp with a BambuLab printer, you need to install the Companion plugin on an external device, e.g. a spare Raspberry Pi zero. The plugin will run on this machine and connect over the local network to your printer. 

The Companion Plugin is 100% optional and only required for notifications and Live Activities.

> [!NOTE]  
> Support for BambuLab was added with OctoApp 3.0

> [!NOTE]  
> The RTSP webcams of the X and H series as well as the P2S are not supported in the app, but for OctoApp on Android you can use [this workaround](#workaround-for-rtsp-cameras-with-octoapp-for-android) when configuring the Companion via Docker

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

### Workaround for RTSP cameras with OctoApp for Android

The RTSP streams of the X, H and P2 series printers are not supported by the native video player component but you can use [bambux1cstreamer](https://github.com/ptbsare/bambux1cstreamer) to convert the stream of the printer to a format OctoApp on Android can use. This workaround is not applicable for OctoApp on iOS.

It is recommended to set up the [OctoApp Companion via Docker](https://github.com/crysxd/OctoApp-Plugin/wiki/Installation-with-Docker) for this workaround. Configure the OctoApp Companion as described in Docker Compose and add this service to your `docker-compose.yml`:

```
bambu_rtsp_streamer:
    image: [ghcr.io/ptbsare/bambux1cstreamer:latest](http://ghcr.io/ptbsare/bambux1cstreamer:latest)
    restart: unless-stopped
    ports:
      - "8554:8554"
      # Disabled WebRTC ports as they don't seem to work anyway
      #- "33003:33003"
      #- "33005-33099:33005-33099/udp"

    environment:
      - RTSP_URL=rtsps://bblp:{{accessCode}}@{{printerIp}}/streaming/live/1
```

Make sure to replace `{{accessCode}}` with your printer's LAN Access Code and `{{printerIp}}`

In OctoApp, go to main menu > Settings > Edit (your Bambu printer) > Manage Webcams > Add webcam. Configure the new webcam as:
- Type: `RTSP`
- Stream URL: `rtsp://{{pi ip address}}:8554/stream` (replace {{pi ip address}} with the IP of the Pi you are running the Companion and x1cstreamer on)

OctoApp will now show the webcam in the app, but will not be able to use snapshots e.g. in widgets or notifications.