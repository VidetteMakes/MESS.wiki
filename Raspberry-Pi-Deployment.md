# Deploying MESS on a Raspberry Pi
This setup assumes that you already have a Microsoft SQL Server database for MESS up and running. For information on how to setup Microsoft SQL Server for production, visit [here](https://learn.microsoft.com/en-us/sql/database-engine/install-windows/install-sql-server?view=sql-server-ver17).

## Step 1
**Flash an  SD Card with the latest 64 bit Raspberry Pi OS.**

This can be done in any way you wish, although the simplest way to do so is with the [Raspberry Pi Imager](https://www.raspberrypi.com/software/). All variants of the OS (the standard install, install with additional recommended software, or the Lite version ) will all work. The Raspberry Pi Imager software conveniently allows you to set a custom username, hostname, and password. Like always, remember to take note of what you choose for these.

## Step 2
**Connect your Pi to the Internet**

Once you can boot into your Pi, connect it to the Internet. 

**Important Note:** Because this Pi will be running a web server, it is recommended to assign your Pi a static IP address to make full DNS setup easier. However, because the Raspberry Pi OS comes with mDNS, this is not essential.

## Step 3 (Optional)
**Enable Raspberry Pi Connect**

If you would like easy remote access to your Pi from anywhere in the world with an Internet connection, check out [Raspberry Pi Connect](https://www.raspberrypi.com/software/connect/)