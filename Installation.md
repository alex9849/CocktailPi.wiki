To use the Cocktailmaker we have to install it first. The following instructions have been tested on a _**RaspberryPi 4**_ with _**Raspberry Pi OS Lite 64 bit**_!

### Install the database
The Cocktailmaker uses a postgres database.
You need to install postgres first:
```bash
sudo apt update && sudo apt -yq upgrade
sudo apt install postgresql
```

Afterwards you can su to the postgres user and go to the home directory...:
```bash
sudo su postgres
cd ~
```
...and create a user that the application can use to log into the database. In this case I called the user cocktailmaker:
```
createuser cocktailmaker -P --interactive
```
You have to set a password during the creation process. Remember that password. We need to fill in that password into the application.properties of the Cocktailmaker application.  
You also have to answer some questions about the permissions for the user. Answer every question with no (n).  
Next, you have to create a database. In this case, I called the database 'cocktailmaker'
```bash
createdb cocktailmaker
```
Next, we have to give your newly created user access to the newly created database.
We have to open a SQL-console first:
```bash
psql
```
Afterwards we give your user cocktailmaker access to the cocktailmaker database:
```SQL
GRANT ALL PRIVILEGES ON DATABASE cocktailmaker TO cocktailmaker;
```
We can close the console now:
```SQL
exit
```
Close your terminal window. (Log out of our pi) 

### Install the application
**Log in as the pi user**  
The application requires some dependencies. We install them first:
```bash
sudo apt update && sudo apt -yq upgrade
sudo apt install default-jdk python python3-pip pigpio python-pigpio python3-pigpio wget alsa-utils python3-pip nano curl
```
Since the cocktailmaker needs to run as root make sure that you are logged in as the root user:
```bash
sudo -i
```
We need to choose an installation folder. I've chosen `/root/cocktailmaker`:
```bash
mkdir -p /root/cocktailmaker
cd /root/cocktailmaker
```
Download the application and configuration into the same folder:
```
wget https://github.com/alex9849/pi-cocktail-maker/releases/latest/download/server.jar -O cocktailmaker.jar
wget https://raw.githubusercontent.com/alex9849/pi-cocktail-maker/master/script/files/application.properties -O application.properties
```
Now you can edit the application.properties and fill in your database details:
```bash
nano application.properties
```
You should see a text similar to this:
```
spring.datasource.url=jdbc:postgresql://localhost:5432/cocktailmaker
spring.datasource.username=cocktailmaker
spring.datasource.password=Chang3M3OnPr0duct1on
```
If you've striclty followed the previous tutorial, you only need to exchange the password (here `Chang3M3OnPr0duct1on`) to the password that you've selected as you've created your database user. Example: If you selected the password `TheChangedPassword`, you need to make the following changes. Change the line with `spring.datasource.password=Chang3M3OnPr0duct1on` to `spring.datasource.password=TheChangedPassword`. Afterwards save your configuration file that you are currently editing with `Strg + X` on a german keyboard or `Ctrl + X` on a different one.


Create a symlink from the cocktailmaker.jar to /etc/init.d:
```bash
sudo ln -s /root/cocktailmaker/cocktailmaker.jar /etc/init.d/cocktailmaker
sudo chmod +x /etc/init.d/cocktailmaker
```
Reload systemctl and add the application to the autostart:
```bash
sudo systemctl daemon-reload
sudo update-rc.d cocktailmaker defaults
```
The cocktailmaker should now start on reboot. All logs will be written to `/var/log/cocktailmaker.log`.
You can also manually start the cocktailmaker without rebooting:
```bash
service cocktailmaker start
```

The webinterface should be reachable on port 80. You can reach the application through the network. The default login credentials are:  
User: `admin`  
Password: `123456`

### Adding pumps
Next, you need to add your pumps. Go to 'Administration' -> 'Pumps' and click 'Add pump'. Fill in the form shown. Notice that the field 'BCM-Pin' is not the GPIO-Pin. BCM refers to the 'Broadcom SOC channel' number. The BCM number is the number, that is used inside the chip of the Raspberry Pi and determines the GPIO-Pin that should be used. These numbers may change between different board versions. You can find the mapping in the documentation of your Raspberry Pi board. Read more about the BCM mapping here: https://pi4j.com/getting-started/understanding-the-pins/#overview

### Using a touchscreen
This step is optional. You can control the cocktailmaker through your network. But if you have a touchscreen and want to use it, you might want to follow these steps:  
Please login as pi user and download these files into the folder `/home/pi/wait-for-app-html`:
```bash
mkdir -p /home/pi
cd /home/pi
wget https://github.com/alex9849/pi-cocktail-maker/releases/latest/download/wait-for-app.tar
```
unpack them and delete the tar archive:
```bash
tar -xf wait-for-app.tar
rm wait-for-app.tar
```
Note that the wait-for-app folder contains a html file that is shown as long as the real application is in its startup process. In case you've changed the application port, you also have to edit the `url`-constant in your `index.html`-file in the `wait-for-app-html`-folder to match the correct server address and port!  

Sudo to the root user:
```bash
sudo -i
```
Install the needed dependencies:
```bash
apt install --no-install-recommends xserver-xorg x11-xserver-utils xinit openbox
apt install --no-install-recommends chromium-browser rpi-chromium-mods libgles2-mesa libdbus-glib-1-2 
# if you use Bullseye
apt install libevent-2.1-7 libvpx6 libgtk-3-common libdbus-glib-1-2
```

Configure the auto login. In case you get asked for the user for which the settings should be applied select the `pi`-user:
```bash
raspi-config
```
Go to `System Options` --> `Boot / Auto Login` --> `Console Autologin`  

Next, we have to setup openbox:
```bash
nano /etc/xdg/openbox/autostart
```
Fill in the following content:
```bash
# Disable any form of screen saver / screen blanking / power management
#xset s off
#xset s noblank
#xset -dpms

xset +dpms
xset s blank
xset 0 0 120

# Allow quitting the X server with CTRL-ATL-Backspace
setxkbmap -option terminate:ctrl_alt_bksp

# Start Chromium in kiosk mode
sed -i 's/"exited_cleanly":false/"exited_cleanly":true/' ~/.config/chromium/'Local State'
sed -i 's/"exited_cleanly":false/"exited_cleanly":true/; s/"exit_type":"[^"]\+"/"exit_type":"Normal"/' ~/.config/chromium/Default/Preferences

chromium-browser /home/pi/wait-for-app-html/index.html --enable-extensions --disable-component-update --check-for-update-interval=31536000 --enable-features=OverlayScrollbar --disable-features=OverscrollHistoryNavigation
```

Login as the `pi user`...:
```bash
su - pi
```
... and create a `.bash_profile` file for the pi user:
```bash
nano /home/pi/.bash_profile
```
Fill in the following content. In case the file already exists you can just add the content to the end of the file:
```bash
[[ -z $DISPLAY && $XDG_VTNR -eq 1 ]] && startx -- -nocursor
```

Reboot the raspberry now:
```bash
sudo reboot
```

After some time chromium should open and you should see the login page of the webinterface. You may notice that chromium didn't launch in kiosk mode. That's because we are not done yet. Since we want to use a touchscreen we need to add a virtual keyboard. I decided to use a chrome extension.  
I tested some extensions and couldn't find one that was compatible with the webinterface and included an autoshow/hide feature. So I wrote one. You can find it here https://chrome.google.com/webstore/detail/chrome-simple-keyboard/cjabmkimbcmhhepelfhjhbhonnapiipj. (Or this URL, if you don't want to copy the previous one: https://bit.ly/3KrbPwz (Warning: case sensitive!))
Open the URL within chromium and click `Add to Chrome` and on `Add Extension`. Afterwards you can configure the extension in within it's options. You can only select the keyboard language. I added english and german. Click `Save` afterwards.

SSH into your pi again and sudo to the root user:
```bash
sudo -i
```
Open the openbox config again...:
```bash
nano /etc/xdg/openbox/autostart
```
... and replace the old content with this new content:
```bash
# Disable any form of screen saver / screen blanking / power management
#xset s off
#xset s noblank
#xset -dpms

xset +dpms
xset s blank
xset 0 0 120

# Allow quitting the X server with CTRL-ATL-Backspace
setxkbmap -option terminate:ctrl_alt_bksp

# Start Chromium in kiosk mode
sed -i 's/"exited_cleanly":false/"exited_cleanly":true/' ~/.config/chromium/'Local State'
sed -i 's/"exited_cleanly":false/"exited_cleanly":true/; s/"exit_type":"[^"]\+"/"exit_type":"Normal"/' ~/.config/chromium/Default/Preferences

chromium-browser /home/pi/wait-for-app-html/index.html --kiosk --enable-extensions --disable-component-update --check-for-update-interval=31536000 --enable-features=OverlayScrollbar --disable-features=OverscrollHistoryNavigation
```
Reboot the pi afterwards:
```
reboot
```

You are done. Have fun! If you like the project, please consider staring it. :)