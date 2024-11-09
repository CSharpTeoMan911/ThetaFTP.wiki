# Instructions

## Server startup

![Server startup](https://github.com/user-attachments/assets/ad83db72-a799-4a42-8458-741dbc70ef7c)

When the server will start up, it will generate 2 configuration files and these are **server_settings** and **certificate_generation**. The **server_settings** file is the file that is used to configure the server's operation, whereas the **certificate_generation** is the file used by the server to generate self-signed SSL certificates.

## Server configuration

![Server config file](https://github.com/user-attachments/assets/41b26a4b-425b-4515-af9f-a81fe9526ba3)

<br/>
<br/>

### Ip address and port configurations

These attributes will set the server to listen for requests at an assigned IP address and port number. A server/PC has multiple network adapters that are associated with different methods through which the server/PC can access the internet and these are: Ethernet cable adapters, Wifi adapters, and USB adapters. To make the FTP application listen for requests via the Wifi connection use the IP address associated with the Wifi adapter and either use a custom port number or either use the default port number within the configuration file.

#### Get Windows Wifi adapter IP address

Open the terminal as an administrator and enter the command **ipconfig /all**. Afterwards, under the **Wireless LAN adapter Wi-Fi** section, select the IPv4 address.
![GetIPaddressWindows-ezgif com-video-to-gif-converter](https://github.com/user-attachments/assets/80c7efc1-8b07-45f1-831c-205e48d24c9d)


#### Get Linux Wifi adapter IP address

Open the terminal and enter the command **ifconfig**. Afterwards, under the **wlp** section, select the IPv4 address.

![Screencastfrom08-11-2422_20_12-ezgif com-video-to-gif-converter](https://github.com/user-attachments/assets/963a9bc7-6d5d-4848-adba-317ba064c574)

#### Set the IP address and port number in the configuration file

![IP ADDRESS SETUP](https://github.com/user-attachments/assets/dc969b6c-374c-4596-856b-3dcf22f15ca6)

<br/>
<br/>

### Database configurations

The application is using databases as a mean to store, retrieve, and manipulate data related to authentication and validation procedures. The server application is set to use 2 database management systems, and these are **MySQL** and **Firebase**. The server application will use the Firebase database by default. To make the server application use either **MySQL** database or either **Firebase** database, simply set the **use_firebase** property as **true** or **false** within the configuration file.

![Use firebase](https://github.com/user-attachments/assets/f70e8889-e524-474f-a4d0-2440a8895926)

<br/>
<br/>

#### Firebase database configuration

To create a Firebase database firstly, go to [Firebase](https://firebase.google.com), log in, then go to the console section.


![Eva_Capture179515451](https://github.com/user-attachments/assets/cba96eb0-2925-4ec8-985d-b336a08d18c8)

![Eva_Capture201208055](https://github.com/user-attachments/assets/d59ee5ef-00b2-4681-993d-a48bdf092a0a)

<br/>
<br/>

Afterwards, create a project, and add a real-time database.


![Eva_Capture583503170](https://github.com/user-attachments/assets/f32ded8f-f677-4e7a-9889-70dff033c754)


![Eva_Capture1608625053](https://github.com/user-attachments/assets/de0841cd-cdf6-4434-bd1f-8944b9cdbe53)

![Eva_Capture1805680368](https://github.com/user-attachments/assets/d757407a-09c5-4d0e-a5d9-7f22c92641f6)

![Eva_Capture1135152372](https://github.com/user-attachments/assets/246b76ab-68b1-4b83-8d83-16324412c40e)

![Eva_Capture477333791](https://github.com/user-attachments/assets/e12767e2-ce1b-46bf-85c8-447d8e15bd8d)

![Eva_Capture213129208](https://github.com/user-attachments/assets/16e9569d-7ec0-4ebd-91d5-8de2a68582fb)

![Eva_Capture2058375405](https://github.com/user-attachments/assets/abca6667-1c56-44d7-a310-077df97109ff)

<br/>
<br/>

Afterwards, go to the **firebase_database_rules** file and copy the firebase database rules, or copy the firebase database rules below, within the rules section of the Firebase database, and publish them.

```
{
  "rules": {
    ".read": "false",
    ".write": "false",
    "Credentials": {
      ".indexOn": [ "email", "password" ]
    },
    "Accounts_Waiting_For_Approval": {
      ".indexOn": [ "email", "expiry_date", "key" ]
    },
    "Log_In_Sessions": {
      ".indexOn": [ "email", "expiry_date", "key" ]
    },
    "Log_In_Sessions_Waiting_For_Approval": {
      ".indexOn": [ "code", "expiry_date", "key" ]
    },
    "Accounts_Waiting_For_Deletion": {
      ".indexOn": [ "email", "expiry_date", "key" ]
    },
    "Accounts_Waiting_For_Password_Change": {
      ".indexOn": [ "email", "expiry_date", "key" ]
    }
  }
}

```

![Eva_Capture1369751380](https://github.com/user-attachments/assets/4d6edf44-7a7f-4c44-9fd1-3ef2f10ca1bc)

<br/>
<br/>

Afterwards, go to the project settings and select &nbsp; ![image](https://github.com/user-attachments/assets/2ae3583a-d722-4050-b11c-27db0f163593)&nbsp;  to create a web app.

<br/>

![image](https://github.com/user-attachments/assets/dafb74ae-05cc-4831-bfeb-cddc1a1a1ad9)

<br/>

![Eva_Capture817862145](https://github.com/user-attachments/assets/57ab11d0-7406-4a28-901b-b2b2f485938e)

![Eva_Capture1981866421](https://github.com/user-attachments/assets/b2ee46aa-c468-49ee-9c5a-724219433dd7)

![Eva_Capture255429242](https://github.com/user-attachments/assets/b13cfeaa-4f64-4176-acc7-c42f4a29f131)

![Eva_Capture1926040381](https://github.com/user-attachments/assets/b9476bf1-b32c-4636-bdb4-3c8ba252d831)

<br/>
<br/>

Afterwards, copy the **authDomain**, **databaseURL**, and **apiKey** fields within the Firebase configuration file into the server application's configuration file, within their respective fields.

![Eva_Capture353638502](https://github.com/user-attachments/assets/4c1c3d24-4360-402d-bab2-cec07822e217)


![Firebase config](https://github.com/user-attachments/assets/a32dcec1-b614-4323-bdc8-fdf9d5dc753a)

<br/>
<br/>

Afterwards, go to the project settings, select **Service accounts**, and then select **Database secrets**. Copy the database secrets, within the server application's configuration file, within the **firebase_admin_token** field.

![Eva_Capture1004174338](https://github.com/user-attachments/assets/949d7220-61d4-4b14-9084-3cc2440e579a)

![Eva_Capture1034070822](https://github.com/user-attachments/assets/220337e9-36d2-49ce-85e3-2271f56868af)

![Database secrets](https://github.com/user-attachments/assets/6f4bbc04-c9e5-4633-b2bf-30438c3e983c)

<br/>
<br/>

#### MySQL database configuration

To configure **MySQL**, firstly install **MySQL**, either on [Linux](https://www.digitalocean.com/community/tutorials/how-to-install-mysql-on-ubuntu-20-04) or [Windows](https://www.youtube.com/watch?v=YSOY_NyOg40). To install MySQL on Linux simply type the command ```sudo apt-get install mysql-server```, then enter the command ```sudo systemctl start mysql.service``` to start the MySQL server. Afterwards, either use your MySQL root account credentials, or create a new user account and use those credentials to be used by the server application. Within the configuration file, insert your MySQL username into the **mysql_user_id** field, and your MySQL password into the **mysql_user_password** field.

![MySQL user config](https://github.com/user-attachments/assets/b4e076a1-c6a3-4333-9e1b-22c441a253cb)

<br/>
<br/>

Afterwards, log into MySQL command line using either the command ```mysql -u YOUR_USER_ID -p``` or either the command ```PATH_TO_MYSQL/mysql -u YOUR_USER_ID -p```. Then enter the command status, and copy the IP address and port number into the configuration file.

![Eva_Capture1218916785](https://github.com/user-attachments/assets/f346ce9c-128b-44a3-b0d0-7297974f8312)

![Eva_Capture346613550](https://github.com/user-attachments/assets/62c740f8-887b-4af6-a958-23fea6b6a43a)

![MySQL IP address config](https://github.com/user-attachments/assets/db6ede4f-459c-4947-81d2-ae7cb5d64b7b)

<br/>
<br/>

Afterwards, import the application's database file, which is located into the app's directory into MySQL by typing the command: <br/> ```mysql -u [YOUR_USER_ID] -p -e 'CREATE DATABASE ThetaFTP;USE ThetaFTP;SOURCE [PATH_TO_DATABASE_FILE];'```
<br/>
Then, enter into the configuration file the database name, which in this case is ```ThetaFTP``` into the field **mysql_database**.

<br/>
<br/>

### Two step authentication configurations

To enable two step authentication in the app set the field **two_step_auth** to **true**. The application has this field set by default to false. When the app has the two step authentication turned off, the application will complete all the authentication procedures, without sending any codes to the user's email address, thus decreasing the overall security of the application. Once this feature is turned on, the **SMTP** email address, server address, and email's password must be inserted into the configuration file. In this example, the **Gmail** **SMTP** server will be used. To set it up, firstly go to your desired **Google** account, and search for the **App passowrds** option. If you cannot find it, you must set up **2 step authentication** for your **Google** account. After the **App passowrds** option is selected, add an app and copy the generated app password into the configuration file, along with the email address of the **Google** account. You must also set the port number of the **SMTP** server and the **SMTP** server's address. The Google's **SMTP** address is **smtp.gmail.com**, and the port number is **587**, for TLS encrypted operations. For this, **do not** set **smtp_use_ssl** to **true**, because, on the **587** port it will carry out **TLS** operations.

![Eva_Capture580731166](https://github.com/user-attachments/assets/ffd24168-3efc-4121-9241-e261ce7cbdea)

![Eva_Capture2136361943](https://github.com/user-attachments/assets/7339c0d0-64f2-42bf-81a5-9fc3473435b3)

![Eva_Capture726319823](https://github.com/user-attachments/assets/e1e88ec9-4501-4a3b-9254-d8a7351e4abb)

![Eva_Capture724353512](https://github.com/user-attachments/assets/4a8280e9-507f-45ba-8e63-0d1dde437aae)

![SMTP setup](https://github.com/user-attachments/assets/f9bfc200-0c44-4d52-a57e-f50f9b1a8a90)

<br/>
<br/>

### Connection encryption configurations

To encrypt the connection between clients and server the app uses SSL certificates for connection encryption. To enable this feature set the fields, **validate_ssl_certificates** and **use_custom_ssl_certificate** to **true**. If you have configured your PC/server IP address with a DNS server set the **ensure_host_name_and_certificate_domain_name_match** field to **true**. If you have a certified SSL certificate, enter the path to the certificate and its password within the **custom_server_certificate_path** and **custom_server_certificate_password** fields. If you do not have a SSL certificate, generate one by using the server application and set **custom_server_certificate_path** as the path to the self-signed certificate. To generate a self-signed certificate modify the **certificate_generation** file. After the domain name, file name, certificate password, and all the other parameters are set, set the field **generate_certificate** to **true**. This will make the app generate a self signed certificate and add it to the PC/server trusted root certificate store.

<br/>
<br/>

![Certificate generation](https://github.com/user-attachments/assets/27fe4808-f689-4404-9085-bc5fb97a0af0)

![Gen message](https://github.com/user-attachments/assets/f1cc4f42-7b0c-49d1-ace9-0762be65cef1)








