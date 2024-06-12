## After the installation of Nodogsplash, you can not access the admin panel anymore. But, you can still access it, all you have to do is turn off the captive portal.

To access the admin panel simply open PuTTY and connect to your router and paste this piece of code

`/etc/init.d/nodogsplash stop`

Now you can go to 192.168.1.1 on your device and access the OpenWRT admin panel.

To turn the captive portal back on simply restart your router or paste this inside PuTTY

`/etc/init.d/nodogsplash start`


