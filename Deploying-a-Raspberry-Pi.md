**DRAFT**

Configuration options for the script itself.

```yml
pi_username: pi
pi_password: raspberry
identity_file: ~/.ssh/id_rsa.pub
```

Output of a configuration run:

```
--------------------
 Welcome to MkRasPi
--------------------

This program will guide you through creating configurations for remotely deployed Raspberry Pis.

At this point, please connect your Raspberry Pi to the network and obtain its IP addresss.

Enter the IP Address [0.0.0.0]: 10.1.1.50

Pinging the host to make sure it is up .... [PASS]
Copying your public SSH key to the host ... [PASS]
Verifying login using SSH public key ...... [PASS]

Provide a hostname for the Pi [raspberrypi]: officepi

0 - None, I will manually configure the display later.
1 - Panisonic 60" TV (255x255)
2 - Viewsonic 19" Display (1280x1024)

Select from the display options above [0]: 2

Configure wireless access [Yn]: y

Enter the Wireless Access Point name [linksys]: netgear

Enter the Wireless Access Point password [password]: givemeinternet

Set computer to US keyboard? [Yn]: y

Install motion? [Yn]: y

Boot into Kiosk Mode? [Yn]: y

Enter URL of Kiosk [http://127.0.0.1]: http://dashing.example.com

You have created the following configuration:

   Hostname: officepi
   IP Address: 10.1.1.50
   SSH Key Login: Enabled
   Display: Viewsonic 19" Display (1280x1024)
   Wireless: netgear:givemeinternet
   Keyboard: US
   Camera: Yes
   Kiosk: Yes; http://dashing.example.com

Save and run this configuration [Yn]: Y

-------------
 Here we go!
-------------

Saving the configuration to disk .......... [PASS]
Copying display options to Raspberry Pi ... [PASS]
Copying wireless options to Raspberry Pi .. [PASS]
Configuring Keyboard options .............. [PASS]
Configuring Kisok mode options ............ [PASS]
Rebooting the Raspberry Pi ................ [PASS]

Your Raspberry Pi is now configured. To re-run this configuration, use:

  mkraspi officepi

Thanks for using MkRasPi!
```