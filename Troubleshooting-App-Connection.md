# General troubleshooting

Please work off the following checklist with the most common issues:

### 4. Make sure you can open the webinterface on the phone's browser
### 1. WiFi
Make sure you are on the correct WiFi network. This is the most common issue. If your phone and printer are on a different network they can't talk to each other

### 2. octopi.local and other .local addresses
If you a .local address and you are on Android in particular, try to use the IP address of the printer (see below in printer specific troubleshooting on how to find it)

### 3. Make sure to not use HTTPS in your homenetwork
Many people automatically type "HTTPS" but in your home network you use "HTTP" without S. HTTPS requires specific setup and does not work out of the box. Android is also very strict with SSL certificates and rejects self signed certificates if they do not match the system requirements, most importantly a "Subject Alternative Name" (SAN) field.

### 4. Make sure you can open the webinterface on the phone's browser
For OctoPrint, Klipper (Mainsail, Fluidd, Moonraker) and Elegoo Centauri: Open the webinterface in your phone's browser. If this does not work, the issue is not in the app but your phone can't communicate with your printer


# Printer specific troubleshooting
## OctoPrint



#### Finding OctoPrint's IP address


## Klipper / Mainsail / Fluidd / Moonraker

## Elegoo Centauri

## Bambu Lab 



# Still no luck?

Please make sure to go through all steps above to rule out any user error. If you are certain everything is correct and it should work, try to connect in the app one more time but keep the "Need help?" button pressed for 2 seconds. This will trigger a "Feedback" dialog, make sure to include logs, describe your issue and send! I will get back to you usually within 24 hours.