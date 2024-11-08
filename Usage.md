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


#### Firebase database configuration

To create a Firebase database firstly, go to [Firebase](https://firebase.google.com), log in, then go to the console section.


![Eva_Capture179515451](https://github.com/user-attachments/assets/cba96eb0-2925-4ec8-985d-b336a08d18c8)













