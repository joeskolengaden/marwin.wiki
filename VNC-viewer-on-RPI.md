for more details please visit [VNC](https://www.raspberrypi.org/documentation/remote-access/vnc/)

## Enabling VNC Server
On your Raspberry Pi, run the following commands to make sure you have the latest version of VNC Connect

`sudo apt-get update`

`sudo apt-get install realvnc-vnc-server realvnc-vnc-viewer`

## Enabling VNC Server graphically

On your Raspberry Pi, boot into the graphical desktop.

Select **Menu > Preferences > Raspberry Pi Configuration > Interfaces.**

Ensure **VNC **is **Enabled**.

## Enabling VNC Server at the command line

You can enable VNC Server at the command line using raspi-config:

`sudo raspi-config`

Now, enable VNC Server by doing the following:

Navigate to **Interfacing Options**.

Scroll down and select **VNC **> **Yes**.


## Connecting to your Raspberry Pi with VNC Viewer

There are two ways to connect to your Raspberry Pi. You can use either or both, depending on what works best for you.

### Establishing a direct connection

Direct connections are quick and simple providing you're joined to the same private local network as your Raspberry Pi. For example, this might be a wired or wireless network at home, at school, or in the office).

On your Raspberry Pi (using a terminal window or via SSH) use these instructions or run ifconfig to discover your private IP address.

On the device you'll use to take control, download VNC Viewer. For best results, use the compatible app from RealVNC.

Enter your Raspberry Pi's private IP address into VNC Viewer:
