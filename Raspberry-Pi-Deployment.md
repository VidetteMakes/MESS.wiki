# Deploying MESS on a Raspberry Pi
This setup assumes that you already have a Microsoft SQL Server database for MESS up and running. For information on how to setup Microsoft SQL Server for production, visit [here](https://learn.microsoft.com/en-us/sql/database-engine/install-windows/install-sql-server?view=sql-server-ver17).

### 1. Flash an  SD Card with the latest 64 bit Raspberry Pi OS.
This can be done in any way you wish, although the simplest way to do so is with the [Raspberry Pi Imager](https://www.raspberrypi.com/software/). All variants of the OS (the standard install, install with additional recommended software, or the Lite version ) will all work. The Raspberry Pi Imager software conveniently allows you to set a custom username, hostname, and password. Like always, remember to take note of what you choose for these.

### 2. Connect your Pi to the Internet
Once you can boot into your Pi, connect it to the Internet. 

**Important Note:** Because this Pi will be running a web server, it is recommended to assign your Pi a static IP address to make full DNS setup easier. However, because the Raspberry Pi OS comes with mDNS, this is not essential.

### 3. (Optional) Enable Raspberry Pi Connect
If you would like easy remote access to your Pi from anywhere in the world with an Internet connection, check out [Raspberry Pi Connect](https://www.raspberrypi.com/software/connect/)

### 4. Update Raspberry Pi Packages
Before installing dependencies for MESS, we must update all packages on the system. You can use these commands...

```bash
sudo apt update
```

```bash
sudo apt full-upgrade
```

```bash
sudo apt autoremove
```

If prompted to reboot during these updates, it is recommended to do so.

### 5. Install Dependencies
For this deployment setup, we will assume that you would like to run your MESS web server inside a docker container.

To Install Docker

```bash
sudo apt install docker.io
```

To Install .NET

```bash
curl -sSL https://dot.net/v1/dotnet-install.sh | bash /dev/stdin --channel STS
```

After installing dotnet, you will want to include it in your system path. To do this, we can run these commands to append the pathing information to our `.bashrc`.

```bash 
echo 'export DOTNET_ROOT=$HOME/.dotnet' >> ~/.bashrc
```

```bash
echo 'export PATH=$PATH:$HOME/.dotnet' >> ~/.bashrc
```

To apply the .bashrc changes to our current shell session run

```bash
source ~/.bashrc
```

### 6. Download MESS
To ensure compatibility with the auto-update script, run this command to the latest version of MESS into your home directory.

```bash
git clone https://github.com/SensitTechnologies/MESS.git
```

### 7. Set the Repository Directory as Safe for Git
To allow git to work properly with the files created by root from the update script, run this command.
```bash
sudo git config --global --add safe.directory ~/MESS
```
### 8. Update `~/MESS/deployment-resources/raspberry-pi/.env`
Inside this file you should see...
```dotenv
ASPNETCORE_ENVIRONMENT=Production
ConnectionStrings__MESSConnection=Server=YOUR_CONNECTION_STRING_GOES_HERE
```
**Remember to populate your database connection string in this file.** Otherwise, the web server will be unable to connect to your database. To see how you can setup a SQL Server database in a docker container (not recommended for full production scenarios but good for testing) visit the [local deployment wiki page](https://github.com/SensitTechnologies/MESS/wiki/Local-Development).






