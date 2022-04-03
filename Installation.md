## Install the database
The Cocktailmaker uses a postgres database.
First you need to install postgres:
```bash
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
