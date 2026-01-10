Depending on which printer (system) you are using, the login process is a bit different. Please make sure to follow the steps for your printer system


## OctoPrint

### 1. Starting connection
OctoApp supports auto-discovery of OctoPrint. If you are running e.g. an OctoPi it will automatically show up in the "Discovered on your network" section of the login screen. You can select this entry and continue with step 4. If this is not the case for you, please select the `Connect OctoPrint` option.

| Login screen in OctoApp  |
| --- |
| <img height="350" alt="Screenshot_20260110_134629" src="https://github.com/user-attachments/assets/04df7149-0687-4f89-a021-901a76c6f06f" />|


### 2. Entering IP address or hostname
After selecting `Connect OctoPrint`, you are prompted to enter your printer's [URL](#what-is-a-url). You can open OctoPrint in your browser and copy it from the address bar. Make sure to copy everything before the first `/` (unless you have your OctoPrint running at a subpath). If you see numbers after a `:`, this is the port number. Make sure to include it! Hit `Continue`.

If you need to configure special HTTP headers, you can use the `<>` icon to do so. You do not have to add Basic Auth credentials if as you will be prompted for those in the next step.

| Browser window with IP address as URL | Browser window with hostname as URL |  Input in OctoApp  |
|-------|-----|-------|
| <img height="350" alt="Screenshot 2026-01-10 at 13 34 13" src="https://github.com/user-attachments/assets/ed278977-01b8-43d0-93ec-dbc8ab5d62f0" /> | <img height="350"  alt="Screenshot 2026-01-10 at 13 39 20" src="https://github.com/user-attachments/assets/bc58edef-f4da-433e-b5ca-1086dc39190e" />  | <img height="350" alt="Screenshot_20260110_134722" src="https://github.com/user-attachments/assets/43db93ed-351a-41d9-9dee-44279f78cc58" /> |

> [!WARNING]  
> Android has sometimes issues connecting to .local domains. If you usually access your printer via octopi.local or similar, it's adviced to use the printer's IP address. Please see [here](#3-octopilocal-and-other-local-addresses) for more info



### 3. Connection checks
OctoApp will now attempt to connect to your OctoPrint. If the provided information is correct, this will just continue on it's own. If something goes wrong, please double check your input from step 2. and follow the troubleshooting steps on screen and then check the [troubleshooting instructions](#troubleshooting).

| Connection checks  | Failed connection attempt |
| --- | --- |
|<img  height="350" alt="Screenshot_20260110_134828" src="https://github.com/user-attachments/assets/aa528117-9dcc-4e88-a172-9a09d1f552ca" />|  <img  height="350" alt="Screenshot_20260110_135056" src="https://github.com/user-attachments/assets/aaad1f83-eef2-453e-9a52-f6c56bc3454a" /> |


### 4. Grant access
OctoPrint requires confirmation to allow access from OctoApp. When you see the below screen in the app, open OctoPrint in your browser and confirm the access request by clicking `Allow`.

| OctoApp waiting for access  | Access request in OctoPrint webinterface |
| --- | --- |
| <img  height="350" alt="Screenshot_20260110_134832" src="https://github.com/user-attachments/assets/ee67add4-8922-433a-a5cc-cff644b05672" /> |  <img height="350" alt="Screenshot 2026-01-10 at 13 53 23" src="https://github.com/user-attachments/assets/7cc39da4-082a-4ea1-af16-c11b7c99bcbb" /> |

> [!TIP]  
> If you don't see the access request, make sure to have the OctoPrint webinterface open before starting the login flow in OctoApp or try to reload the webinterface when the access request should appear.


### 5. Success
OctoPrint is now connected to OctoApp. Have fun! :)

| Connection ready  |
| --- |
| <img height="350" alt="Screenshot_20260110_135531" src="https://github.com/user-attachments/assets/5652e56b-5ced-4caf-a3be-b917b50bb5bd" />| 



## Klipper / Mainsail / Fluidd / Moonraker

OctoApp connects to the Moonraker web server, which is the underlying server component of Fluidd and Mainsail. 

### 1. Starting connection
Select the "Connect Klipper" option in OctoApp's login screen

| Login screen in OctoApp  |
| --- |
| <img height="350" alt="Screenshot_20260110_134629" src="https://github.com/user-attachments/assets/04df7149-0687-4f89-a021-901a76c6f06f" />|


### 2. Entering IP address or hostname
After selecting `Connect Klipper`, you are prompted to enter your printer's [URL](#what-is-a-url). You can open Mainsail or Fluidd in your browser and copy it from the address bar. Make sure to copy everything before the first `/` (unless you have your Mainsail or Fluidd running at a subpath). If you see numbers after a `:`, this is the port number. Make sure to include it! Hit `Continue`.

If you have both Mainsail and Fluidd installed, OctoApp will use the settings of the web interface you give the URL to in this step. This can influence which webcams you see in the app and other settings like the interface color.

If you need to configure special HTTP headers, you can use the `<>` icon to do so. You do not have to add Basic Auth credentials if as you will be prompted for those in the next step.

| Browser window with IP address as URL | Browser window with hostname as URL |  Input in OctoApp  |
|-------|-----|-------|
| <img height="350" alt="Screenshot 2026-01-10 at 14 36 02" src="https://github.com/user-attachments/assets/ee99e0e5-5b5b-4729-913f-58ddf63300b9" /> | <img height="350" alt="Screenshot 2026-01-10 at 14 32 19" src="https://github.com/user-attachments/assets/1ee494cc-a9a2-480a-9bb6-97ffed773da2" /> | <img height="350" alt="Screenshot_20260110_143727" src="https://github.com/user-attachments/assets/0ace6d44-ad0f-4094-8c0e-89fe57ad7354" /> |


> [!WARNING]  
> Android has sometimes issues connecting to .local domains. If you usually access your printer via mainsail.local or similar, it's adviced to use the printer's IP address. Please see [here](#3-octopilocal-and-other-local-addresses) for more info

### 3. Connection checks
OctoApp will now attempt to connect to your Mainsail or Fluidd. If the provided information is correct, this will just continue on it's own. If something goes wrong, please double check your input from step 2. and follow the troubleshooting steps on screen and then check the [troubleshooting instructions](#troubleshooting). If you configured access controls (e.g. username and password) you will be prompted to provide an API key. You can create one in your Fluidd settings.

| Connection checks  | Failed connection attempt |
| --- | --- |
|<img  height="350" alt="Screenshot_20260110_134828" src="https://github.com/user-attachments/assets/aa528117-9dcc-4e88-a172-9a09d1f552ca" />|  <img  height="350" alt="Screenshot_20260110_135056" src="https://github.com/user-attachments/assets/aaad1f83-eef2-453e-9a52-f6c56bc3454a" /> |


### 4. Success
Mainsail or Fluidd is now connected to OctoApp. Have fun! :)

| Connection ready  |
| --- |
| <img height="350" alt="Screenshot_20260110_135531" src="https://github.com/user-attachments/assets/5652e56b-5ced-4caf-a3be-b917b50bb5bd" />| 


## Elegoo Centauri

> [!WARNING]  
> These steps are only for the Elegoo **Centauri**, not for other Elegoo models. Other Elegoo machines that are network enabled use Klipper, please follow these steps. You can connect any Elegoo machine to OctoApp via OctoPrint and a USB cable connection to the device running OctoPrint (Raspberry Pi, old laptop, ...)

### 1. Starting connection
Select the "Connect Elegoo Centauri" option in OctoApp's login screen

| Login screen in OctoApp  |
| --- |
| <img height="350" alt="Screenshot_20260110_134629" src="https://github.com/user-attachments/assets/04df7149-0687-4f89-a021-901a76c6f06f" />|


### 2. Entering IP address or hostname
After selecting `Connect Elegoo Centauri`, you are prompted to enter your printer's [URL](#what-is-a-url). You can open Mainsail or Fluidd in your browser and copy it from the address bar. Make sure to copy everything before the first `/` (unless you have your Mainsail or Fluidd running at a subpath). If you see numbers after a `:`, this is the port number. Make sure to include it! Hit `Continue`.

If you have both Mainsail and Fluidd installed, OctoApp will use the settings of the web interface you give the URL to in this step. This can influence which webcams you see in the app and other settings like the interface color.

If you need to configure special HTTP headers, you can use the `<>` icon to do so. You do not have to add Basic Auth credentials if as you will be prompted for those in the next step.

| IP address in printer network settings |  Input in OctoApp  |
|-------|-----|
| <img height="350" alt="Screenshot_20260110_144616" src="https://github.com/user-attachments/assets/3379f9bc-2571-4c66-9631-3c5c1cb1a044" /> | <img height="350" alt="Screenshot_20260110_144828" src="https://github.com/user-attachments/assets/b79449e2-3201-45c4-94a9-710348d525f7" />|

### 3. Connection checks
OctoApp will now attempt to connect to your Elegoo Centauri. If the provided information is correct, this will just continue on it's own. If something goes wrong, please double check your input from step 2. and follow the troubleshooting steps on screen and then check the [troubleshooting instructions](#troubleshooting).

| Connection checks  | Failed connection attempt |
| --- | --- |
|<img height="350" alt="Screenshot_20260110_144616" src="https://github.com/user-attachments/assets/9ea40f64-3ac6-43bb-a9a2-41bb38663c08" />|  <img height="350" alt="Screenshot_20260110_145928" src="https://github.com/user-attachments/assets/abd08082-e580-4aad-a08a-135c70915548" /> |


### 4. Success
You Elegoo Centauri is now connected to OctoApp. Have fun! :)

| Connection ready  |
| --- |
| <img height="350" alt="Screenshot_20260110_135531" src="https://github.com/user-attachments/assets/5652e56b-5ced-4caf-a3be-b917b50bb5bd" />| 



## Bambu Lab 

### 1. Starting connection
OctoApp will attempt to automatically discover your Bambu Lab printer. If your printer is shown after a few seconds, you can select it and skip to step 3. Your printer is not always automatically discovered; so if your printer doesn't show up, select the "Connect Bambu Lab" option in OctoApp's login screen

| Login screen in OctoApp  |
| --- |
|  <img height="350" alt="Screenshot_20260110_151748" src="https://github.com/user-attachments/assets/050207fe-0004-4056-81dd-f379ea2f079e" /> |


### 2. Entering IP address
After selecting `Connect Bambu Lab`, you are prompted to enter your printer's [IP](#what-is-a-ip). You can find your printer's IP address on the display of your printer in the network settings.


| IP address in printer network settings |  Input in OctoApp  |
|-------|-----|
|  <img height="350" src="https://github.com/user-attachments/assets/865006c4-3132-4859-a2f9-89f74eb8b0a9" /> |  <img height="350" alt="Screenshot_20260110_154643" src="https://github.com/user-attachments/assets/1e1d2e4d-7dbd-4174-9403-9e7005d33fc3" />|

### 3. Connection checks
OctoApp will now attempt to connect to your Bambu Lab. If the provided information is correct, this will just continue on it's own. If something goes wrong, please double check your input from step 2. and follow the troubleshooting steps on screen and then check the [troubleshooting instructions](#troubleshooting).

Sometimes Bambu Lab printers reject the initial connection attempt from OctoApp. Make sure to retry a few times. During login, OctoApp doesn't automatically reattempt the connection.

| Connection checks | Failed connection attempt |
| --- | --- |
| <img height="350" alt="Screenshot_20260110_154650" src="https://github.com/user-attachments/assets/f8285595-bee3-4ea1-98e2-ee5851f4f54d" />| <img height="350" alt="Screenshot_20260110_154837" src="https://github.com/user-attachments/assets/a22e5db3-68f1-4bff-b783-cd9cc15d5ddc" /> |

### 4. Enter credentials

Once connected to your Bambu Lab printer, OctoApp will ask you to provide the "LAN access code" and "Printer serial number". Both values can be found in the settings of your printer.

- To obtain the "LAN access code" open the "LAN Only Mode" settings and activate it. On most Bambu printers the "LAN Only Mode" can be disabled again after OctoApp is connected. The "LAN access code" is usually a number like 42243108.
- To obtain the "Printer serial number" go to the "Device settings" on your printer. The serial number is a lengthy combination of letters and number. 

| LAN access code | Printer serial number | Input in OctoApp |
| --- | --- | --- |
| <img height="350" alt="Screenshot_20260110_154650" src="https://github.com/user-attachments/assets/a76e1683-06be-4a90-897c-fac023ef5d47" />| <img height="350" alt="Screenshot_20260110_154837" src="https://github.com/user-attachments/assets/58ab86e8-3885-468f-b378-dddf2259faad" /> | <img height="350" alt="Screenshot_20260110_155954" src="https://github.com/user-attachments/assets/be6da621-6231-4d69-a966-a8cb6c6068ef" /> |

Please make sure both values are correct and have no typos!



### 5. Enabling Dev Mode (newer firmwares only)

The app might prompt you to enable the "Dev Mode" on your printer. Without this setting enabled OctoApp can read your printers status but can't make alterations like starting or pausing a print. The "Dev Mode" was introduced to discourage usage of 3rd party solutions like OctoApp with your printer. Bambu Lab argues it increases the security, but your printer is only available in your safe home network, making this argument invalid. **You can disable Dev Mode later on at any time.**

### 6. Success
You Bambu Lab printer is now connected to OctoApp. Have fun! :)

| Connection ready  |
| --- |
| <img height="350" alt="Screenshot_20260110_135531" src="https://github.com/user-attachments/assets/5652e56b-5ced-4caf-a3be-b917b50bb5bd" />| 


# General knowledge

## What is an IP address?
An IP address is a network address that is needed to connect to another device on the network. IP addresses are only valid in your local network can can't be reached from the outside (internet) or from another WiFi network. In your home network, an IP address usually has 4 blocks of numbers joined with dots, the first two almost always being 192.168 (e.g. 192.168.1.0)

> [!TIP]  
> One device can have more than one IP address if it's connected to the network multiple times, e.g. once via WiFi and once via an Ethernet cable

> [!TIP]  
> Cheap routers or router with many devices connected may change your printer's IP address over time. You can ask ChatGPT on instructions on how to assign a static IP address to your printer. This process varies per router model, thus I can't give specific instructions here. Having a static IP address configured for your printer is **highly** recommened.

## What is a host name?
A host name is a reference to a device on the network. Hostnames can be resolved to an IP address via your router or by asking every device in the network if they are referred by a certain hostname (mDNS "zero conf networking").

### Manually resolve a hostname

You can manually resolve a hostname to an IP address on your Windows PC, Mac or Linux machine. Simply open a console / terminal window:

 - On windows, press windows key + R. Type cmd in the input box and press enter
 - On macOS, press cmd + space bar. Type "Terminal" and select the Terminal app
 - On Linux, you know what to do :)

In the terminal / console window type ping {hostname} (replace {hostname} with the hostname you want to resovle, e.g. octopi.local) and press enter. The hostname must not include `http://` or anything after `:` or `/`. You will see multiple lines like this where the 4 number blocks with dots after the from are the [IP address](#what-is-an-ip-address) you are looking for:

```
64 bytes from 100.99.72.31: icmp_seq=0 ttl=64 time=1.781 ms
```

## What is a port number?
Each network device has 65000 "ports" that can be used to connect to a specific application on this network device. Some printer webinterfaces might not run on the standard HTTP port 80 (443 for HTTPS) in which case you need to specify the port number.

## What is a URL?
A URL is a "link" to a resource on the network. It consists of 4 parts:

- Protocol (always `http://` or `https://`). OctoApp will assume `http://` if not specified.
- [IP address](#what-is-an-ip-address) or [hostname](#what-is-a-host-name).
- Port (e.g. `80` or `5000`). OctoApp will assume `80` for `http://` and `443` for `https://` if not specified.
- Path (e.g. `/printer`). This is optional and will default to `/` if not specified.

Examples:

- `http://octopi.local:80`: Protocol HTTP, hostname `octopi.local`, port 80
- `http://octopi.local:5000`: Protocol HTTP, hostname `octopi.local`, port 5000
- `octopi.local:5000`: Protocol HTTP (implied), hostname `octopi.local`, port 5000
- `octopi.local`: Protocol HTTP (implied), hostname `octopi.local`, port 80 (implied)
- `octopi.local/printer`: Protocol HTTP (implied), hostname `octopi.local`, port 80 (implied), path `/printer`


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

## 6. Special case: Reverse Proxy setup
If you use a reverse proxy please make sure web socket connections are properly upgraded. By default, this is not the case and prevents OctoApp from connecting. The OctoPrint documentation has (sample configurations)[https://community.octoprint.org/t/reverse-proxy-configuration/1107#configuration-examples-2] for common reverse proxy setups. You can also ask ChatGPT to check your config and to enabled websocket upgrades.

## Still no luck?

> [!TIP]  
> ChatGPT is very good at troubleshooting. Tell ChatGPT which printer and printer system you have (e.g. OctoPrint or Klipper) and that you want to connect OctoApp but encounter an issue. Add the error message you get as well as what URL you entered in OctoApp.


Please make sure to go through all steps above to rule out any user error. If you are certain everything is correct and it should work, try to connect in the app one more time but keep the "Need help?" button pressed for 2 seconds. This will trigger a "Feedback" dialog, make sure to include logs, describe your issue and send! I will get back to you usually within 24 hours.