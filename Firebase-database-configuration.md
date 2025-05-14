![Firebase Logo](https://github.com/user-attachments/assets/1e252f1d-5af9-41a9-9740-13c757f23eae)

# Create a Firebase project

![Eva_Capture730658673](https://github.com/user-attachments/assets/6cbb62b4-ca42-4133-9e53-8c8841bf921c)
![Eva_Capture1624227105](https://github.com/user-attachments/assets/2f2a1e66-e11e-44c6-b92c-d8332f15ea2a)
![Eva_Capture2118563010](https://github.com/user-attachments/assets/36c33352-0055-4eba-863c-32d89d349373)

# Create a Real-Time database

![Eva_Capture943251498](https://github.com/user-attachments/assets/e710b015-a273-4c11-94ff-744b7d3be0cc)
![Eva_Capture373120185](https://github.com/user-attachments/assets/d7c0741b-9f63-46e7-810c-238d2fef3a28)
![Eva_Capture134707599](https://github.com/user-attachments/assets/bd875b93-8534-497f-a630-1ffaf8496d95)

# Set the database rules

Copy the database rules from the **firebase_database_rules.json** into the rules section of the **Firebase real-time database**. The file can be found in both the release binaries as well as the application's source code.

![Eva_Capture1144461688](https://github.com/user-attachments/assets/ce0046cd-1e1f-4f62-b926-81406834a129)
![Eva_Capture2054255715](https://github.com/user-attachments/assets/77152907-ba74-4215-95ff-b5f33e9bdbb1)

# Create a Firebase Web App

![Eva_Capture286435708](https://github.com/user-attachments/assets/a7ec5211-59cf-4bd0-a81f-a83dba6e5f5c)
![Eva_Capture1021315879](https://github.com/user-attachments/assets/8a744965-2192-4504-ab00-a47ef9283714)
![Eva_Capture1649772397](https://github.com/user-attachments/assets/7d8b6fe6-44f4-45f8-9978-dc307613eb0b)
![Eva_Capture1656007421](https://github.com/user-attachments/assets/3d81d0c4-f648-449b-b54c-a9f9ce8b3b5b)

# Configure the server configuration file (appsettings.json / appsettings.Development.json)

## Set the server to use Firebase as the database system

The server is pre-configured to use **MySQL** database by default. To set the server to use **Firebase** as its database system, set the value of the field **use_firebase** in the configuration file to **true** as shown below.

```
...
 "use_firebase": true,
...
```

## Set the database url, api key, and authorisation domain

Copy the fields **authDomain**, **databaseURL**, and **apiKey** from the Firebase app configuration file into their respective fields within the server configuration file.

```
...
  "firebase_database_url": "https://thetatest-57a1f-default-rtdb.firebaseio.com",
  "firebase_api_key": "AIzaSyC-r3ggHI84_f6MkRf5ZK9vxMkCGA26BW4",
  "firebase_auth_domain": "thetatest-57a1f.firebaseapp.com",
...
```

![Eva_Capture1721544213](https://github.com/user-attachments/assets/8026bafc-9c5e-4d2c-a2d8-d788ad3b4e7d)

## Set the database admin token 

Copy the database admin token from the **Database Secrets** section of the project section into its respective field within the configuration file as shown below.

```
...
 "firebase_admin_token": "MBZuiQKDoNQ3ocZyhJNi7YWBTcA2FGbY8EyRsOSm",
...
```

![Eva_Capture341175733](https://github.com/user-attachments/assets/e71a93e1-e22e-4acf-9514-45226c408259)





