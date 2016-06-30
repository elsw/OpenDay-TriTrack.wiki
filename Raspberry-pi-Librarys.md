The host raspberry pi was made to be a hotspot using this guide:
https://frillip.com/using-your-raspberry-pi-3-as-a-wifi-access-point-with-hostapd/

The host is on the IP 10.0.0.1 
The best way to edit code easily is to ssh to the pi using putty and Xming and connecting to this IP. If you want to edit client code without taking the box apart, ssh onto the host at 10.0.0.1, then from there ssh to 10.0.0.6, (the IP of the client).

The Ethernet gives internet access for uploading to github. (not sure if the MAC address will still be registered on the university network though...)

Both Pis need the pigpio library for GPIO control. I enable PIGPIO on startup by putting the command "sudo pigpiod" in the /etc/rc.local file

Both TCP startup scripts on both host and client are started in /etc/rc.local.
If you want to edit these scripts you will need to comment out the startup line and start the script manually after a reboot to see the print output.

