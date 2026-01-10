# App login

Depending on which printer (system) you are using, the login process is a bit different. Please make sure to follow the steps for your printer system


## OctoPrint

### 1. Starting connection
OctoApp supports auto-discovery of OctoPrint. If you are running e.g. an OctoPi it will automatically show up in the "Discovered on your network" section of the login screen. You can select this entry and continue with step 4. If this is not the case for you, please select the `Connect OctoPrint` option.

### 2. Entering IP address or hostname
After selecting `Connect OctoPrint`, you are prompted to enter your printer's [URL](#what-is-a-url). You can open OctoPrint in your browser and copy it from the address bar. Make sure to copy everything before the first `/` (unless you have your OctoPrint running at a subpath). If you see numbers after a `:`, this is the port number. Make sure to include it! Hit `Continue`.

|  | |     |
|-------|-----|-------|
| <img width="1110" height="820" alt="Screenshot 2026-01-10 at 13 34 13" src="https://github.com/user-attachments/assets/ed278977-01b8-43d0-93ec-dbc8ab5d62f0" /> | <img width="1110" height="820" alt="Screenshot 2026-01-10 at 13 39 20" src="https://github.com/user-attachments/assets/bc58edef-f4da-433e-b5ca-1086dc39190e" />  | New York |



### 3. Connection checks
OctoApp will now attempt to connect to your printer. If the provided information is correct, this will just continue on it's own. If something goes wrong, please double check your input from step 2. and follow the troubleshooting steps on screen and then check the [troubleshooting instructions](#troubleshooting).

### 4. Grant access
OctoPrint requires confirmation to allow access from OctoApp. When you see the below screen in the app, open OctoPrint in your browser and confirm the access request

### 5. Success
OctoPrint is now connected to OctoApp. Have fun! :)

## Klipper / Mainsail / Fluidd / Moonraker

## Elegoo Centauri

> [!WARNING]  
> These steps are only for the Elegoo **Centauri**, not for other Elegoo models. Other Elegoo machines that are network enabled use Klipper, please follow these steps. You can connect any Elegoo machine to OctoApp via OctoPrint and a USB cable connection to the device running OctoPrint (Raspberry Pi, old laptop, ...)

## Bambu Lab 

# General knowledge

## What is an IP address?
An IP address is a network address that is needed to connect to another device on the network. IP addresses are only valid in your local network can can't be reached from the outside (internet) or from another WiFi network. In your home network, an IP address usually has 4 blocks of numbers joined with dots, the first two almost always being 192.168 (e.g. 192.168.1.0)

> [!TIP]  
> One device can have more than one IP address if it's connected to the network multiple times, e.g. once via WiFi and once via an Ethernet cable

> [!TIP]  
> Cheap routers or router with many devices connected may change your printer's IP address over time. You can ask ChatGPT on instructions on how to assign a static IP address to your printer. This process varies per router model, thus I can't give specific instructions here. Having a static IP address configured for your printer is **highly** recommened.

## What is a host name?
A host name is a reference to a device on the network. Hostnames can be resolved to an IP address via your router or by asking every device in the network if they are referred by a certain hostname (mDNS "zero conf networking").

## What is a host name?
A host name is a reference to a device on the network. Hostnames can be resolved to an IP address via your router or by asking every device in the network if they are referred by a certain hostname (mDNS "zero conf networking").

## What is a URL?
### Manually resolve a hostname
A URL is a "link" to a resource on the network. It consists of 4 parts:

- Protocol (always `http://` or `https://`). OctoApp will assume `http://` if not specified.
- [IP address](#what-is-an-ip-address) or [hostname](#what-is-a-host-name).
- Port (e.g. `80` or `5000`). OctoApp will assume `80` for `http://` and `443` for `https://` if not specified.
- Path (e.g. `/printer`). This is optional and will default to `/` if not specified.

# Troubleshooting

Please work off the following checklist with the most common issues:

## 1. Follow troubleshooting steps in the app
When the connection to your printer fails, OctoApp will give you an error message and specific steps to troubleshoot. Please read them carefully and work them off. 

## 2. WiFi network
Make sure you are on the correct WiFi network. This is the most common issue. If your phone and printer are on a different network they can't talk to each other

## 3. octopi.local and other .local addresses
If you a .local address and you are on Android in particular, try to use the IP address as described below.

### Finding OctoPrint's IP address
Finding your OctoPrint's [IP address](#what-is-an-ip-address) is generally easy. I will assume you can access your OctoPrint webinteface in your browser. The section in red is the IP address. If the section in red (before the first `/` or `:`) is not an [IP address](#what-is-an-ip-address) but a hostname like `octopi.local`, please follow the steps below to resovle the IP address from the [hostname](#what-is-a-host-name)
please follow [these steps](#manually-resolve-a-hostname)
<img width="1110" height="820" alt="Screenshot 2026-01-10 at 13 09 46" src="https://github.com/user-attachments/assets/2c182fcc-85ae-43de-a204-9fa25ddbe02b" />


## 4. Make sure to not use HTTPS in your homenetwork
Many people automatically type "HTTPS" but in your home network you use "HTTP" without S. HTTPS requires specific setup and does not work out of the box. Android is also very strict with SSL certificates and rejects self signed certificates if they do not match the system requirements, most importantly a "Subject Alternative Name" (SAN) field.

## 5. Make sure you can open the webinterface on the phone's browser
For OctoPrint, Klipper (Mainsail, Fluidd, Moonraker) and Elegoo Centauri: Open the webinterface in your phone's browser. If this does not work, the issue is not in the app but your phone can't communicate with your printer



## Still no luck?

Please make sure to go through all steps above to rule out any user error. If you are certain everything is correct and it should work, try to connect in the app one more time but keep the "Need help?" button pressed for 2 seconds. This will trigger a "Feedback" dialog, make sure to include logs, describe your issue and send! I will get back to you usually within 24 hours.