The installation on Klipper can be performed manually or using KIAUH

# 1a. Installation using KIAUH
- Connect to your machine via SSH
- Run `~/kiauh/kiauh.sh`
- If prompted, perform an update of KIAUH
- Enter `1` and confirm with enter to start the "Install" menu
- Enter the number corresponding to OctoApp and confirm with enter
- The installation is now started, follow the prompts on screen

# 1b. Script installation
- Connect to your machine via SSH
- Run `bash -c "$(wget -qO- https://octoapp.eu/install.sh)"`
- The installation is now started, follow the prompts on screen

# 1c. Manual installation
- Connect to your machine via SSH
- Run `git clone https://github.com/crysxd/OctoApp-Plugin octoapp`
- Run `cd octoapp`
- Run `./install.sh`
- The installation is now started, follow the prompts on screen


# 2. Connect the app
Well, not much to do! Next time you use OctoApp the app will register with the plugin automatically and will receive notifications moving forward. If the app doesn't connect to the plugin for 14 days, the plugin will automatically remove the app...until the app registers itself again automatically.

# Using one Klipper Host for multiple Printers
If you are using one Klipper host for multiple printers you can install the plugin multiple times via KIAUH. In this setup you usually have one Moonraker instance per printer but only one Mainsail or Fluidd and one crowsnest for the webcam. Normally, you should configure OctoApp with the port of the web UI you are using as the app will also sync color and name settings. In this setup, connect the app with the Moonraker port for the printer you want to connect instead. This is normally `7125`, `7126`, ...

> [!TIP]  
> If you install Mainsail and Fluidd in this setup, OctoApp will prefere the color and printer name settings from Mainsail. Usually OctoApp will detect which webinterface the URL the app is using points to and prefer this one, but because you point OctoApp to Moonraker in this setup the app can't do this.

This setup will work out of the box with exception for the webcam, if the webcam is configured as `/webcam/?action=stream`. This webcam configuration will result in [OctoApp attempting to use the Moonraker port for the webcam](https://github.com/crysxd/OctoApp-Plugin/wiki/Webcam-configuration#how-octoapp-handles-webcam-urls-and-paths). You can solve this by changing the webcam URL in the Mainsail or Fluidd settings to `/webcam/?action=stream&octoAppPortOverride=80` (assuming 80 is where Mainsail, Fluidd or crowsnest is running. This little [trick](https://github.com/crysxd/OctoApp-Plugin/wiki/Webcam-configuration#overriding-webcam-port) will point OctoApp to the correct webcam port

