In order to use the Cocktailmaker we have to install it first. The following instruction has been tested on a RaspberryPi 4 with Raspbian Lite 64 bit!

### Install the database
The Cocktailmaker uses a postgres database.
You need to install postgres first:
```bash
sudo apt update && apt -yq upgrade
sudo apt install postgresql
```

Afterwards you can su to the postgres user...:
```bash
sudo su postgres
```
...and create a user that the application can use to log into the database. In this case I called the user cocktailmaker:
```
createuser cocktailmaker -P --interactive
```
You have to set a password during the creation process. Remember that password. We need to fill in that password into the application.properties of the Cocktailmaker application.  
You also have to answer some questions about the permissions for the user. Anwser every question with no (n).  
Next you have to create a database. In this case I called the database 'cocktailmaker'
```bash
createdb cocktailmaker
```
Next we have to give your newly created user access to the newly created database.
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

### Install the application
The application required some dependencies. We install them first:
```bash
sudo apt update && apt -yq upgrade
sudo apt install default-jdk python python3-pip pigpio python-pigpio python3-pigpio wget alsa-utils python3-pip nano
```
Since the cocktailmaker needs to run as root make sure that you are logged in as the root user:
```bash
sudo -i
```
We need to choose an installation folder. I've chosen `/root/cocktailmaker`:
```bash
mkdir -i /root/cocktailmaker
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