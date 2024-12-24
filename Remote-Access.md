OctoApp on it's own does not offer remote access as this always requires additional setup and a server in many cases. Below you find a range of options and how to configure them.

# Obico and OctoEverywhere
These are services specifically made for 3D printer remote access and offer free tiers as well as extended functionality for a monthly fee. You can follow their manuals on how to set the service up. Once you are done with the setup, open OctoApp and navigate to main menu > OctoPrint/Mainsail/Fluidd > Configure Remote Access. The app will show the OctoEverywhere and Obico options and you can connect the service.

# Tailscale
Tailscale is a general free purpose tool to access your local network. It requires a small tool running on your printer and an app on the end device you want to use to access your printer. It acts as a VPN connection to your private devices, usually with a direct connection or via a relay server offered by tailscale. It's a very secure solution to access your devices at home from anywhere.

You can sign up for Tailscale online and then install Tailscale on your printer or Raspberry Pi using the download here: [https://tailscale.com/download/linux](https://tailscale.com/download/linux). After tailscale is running on your printer or Raspberry Pi, install the Tailscale app on your phone. Sign in to the Tailscale app and activate the VPN. Open OctoApp and go to main menu > OctoPrint/Mainsail/Fluidd > Configure Remote Access > Manual. Enter the printer's Tailscale IP address, which you can copy from the Tailscale app. Usually it looks like `100.x.x.x`.

You do not require a username and password in OctoApp because the IP is only reachable via your private tailscale tunnel.

# ngrok
TBD

# Port forwarding
TBD