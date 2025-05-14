
![MySQL Logo](https://github.com/user-attachments/assets/3877274e-f334-4b85-a4f9-d6b8355795a3)


# Download MySQL

## Windows

Download [MySQL Installer](https://dev.mysql.com/downloads/installer/), which allows for a greater range of tools to be downloaded with a greater ease, including the **MySQL Workbench IDE**, or download the [MySQL Server](https://dev.mysql.com/downloads/mysql/8.0.html) for a minimal installation which includes only the **MySQL Database Management System**.

## Linux

Install **MySQL Server** using the **apt** repository.
```
# Install MySQL Server
sudo apt update
sudo apt install mysql-server

# Install MySQL Workbench
sudo apt install mysql-workbench
```

Start **MySQL Server**
```
sudo mysql
```

After the **MySQL** shell started, enter the command below to set a password for the **root** account.
```
ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'password';
```

# Import the application database file

The database file is named **Theta_FTP.sql**, and is included both in the application's source code and the release binaries. Simply run the command below to create the database and load the tables and triggers into MySQL for the applications database, from the database file.

```
##############################################################################################################################
#                                                              NOTE                                                          #
##############################################################################################################################
# Use '/' as path separators on both Windows and Linux                                                                       #
#                                                                                                                            #
# (e.g. Linux) mysql -u root -p -e "CREATE DATABASE thetadrive;USE thetadrive;SOURCE /etc/database/Theta_FTP.sql;"           #
#                                                                                                                            #
# (e.g. Windows) mysql -u root -p -e "CREATE DATABASE thetadrive;USE thetadrive;SOURCE C:/Users/User/Desktop/Theta_FTP.sql;" #
##############################################################################################################################

mysql -u root -p -e "CREATE DATABASE thetadrive;USE thetadrive;SOURCE /etc/database/Theta_FTP.sql;"
```

# Configure the server configuration file (appsettings.json / appsettings.Development.json)

The configurations are loaded into the application at start-up. Any configuration updated or inserted into the configuration file require the application to be restarted to be processed by the application.

## Set the server to use MySQL as the database system

The server application comes pre-configured by default to use **MySQL** as the database system. If the configuration changed and/or it does not use the MySQL database, set the **use_firebase** field with the value **false**, as shown below.

```
...
 "use_firebase": false,
...
```

## Configure the IP address of the database

The server application comes pre-configured by default to use the **127.0.0.1** IP address to communicate with the database. If **MySQL** was installed on another server and/or is configured to listen for connections on another address, configure the server to connect to the **MySQL** IP address by modifying the field below.

```
...
 "mysql_server_address": "127.0.0.1",
...
```

## Configure the port of the database

The server application comes pre-configured by default to use the **3306** port communicate with the database. If **MySQL** is configured to listen for connections on another port, configure the server to connect to the **MySQL** port number by modifying the field below.

```
...
 "mysql_server_port": 3306,
...
```

## Configure the database account

The server application comes pre-configured by default to use the **root** account for database queries. If you wish to use another account to perform database queries, change the **MySQL** account by modifying the field below.

```
...
 "mysql_user_id": "root",
...
```

## Configure the database account password

To set the password for the **MySQL** user account, modify the field below in the server's configuration file.

```
...
 "mysql_user_password": "!!! REPLACE WITH MYSQL USER PASSWORD !!!",
...
```

## Configure the database name

The server application comes pre-configured by default to use the **thetadrive** database name as the server's database. If the application's database was created under a different name, modify the field below in the server's configuration file.

```
...
 "mysql_database": "thetadrive",
...
```









    