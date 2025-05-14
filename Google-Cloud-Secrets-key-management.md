# Increased security by using Google Cloud Secrets

The **MySQL password**, **Firebase database admin token**, **SMTP password**, **server salt**, **SSL certificate password**, and the **AES key**, can be stored securely in the **Google Cloud** without exposing them to attackers by storing them in plain-text within the configuration file. This is the recommended way of setting up and storing the passwords and keys within this server application.

# Enable the Google Secrets API

## Create Google Cloud project

Create a **Google Cloud** account, navigate to the console, and create a project.

![Eva_Capture378006189](https://github.com/user-attachments/assets/a23c1d49-e405-4730-99a5-60a57996db9a)
![Eva_Capture1598796003](https://github.com/user-attachments/assets/4c78f9bc-2d2f-43eb-98fe-0f6c6e72afed)

## Enable Google secrets API

Afterwards, go in the API section and enable the **Google Secrets API**

![Eva_Capture580510500](https://github.com/user-attachments/assets/1fb8d17d-d189-4c2b-97b0-a8276cea7da7)
![Eva_Capture1806158897](https://github.com/user-attachments/assets/3e895731-a45c-4d94-aab9-ff7518a23d67)
![Eva_Capture126671354](https://github.com/user-attachments/assets/b1d2b097-c2c1-4802-b670-f187915a5eeb)
![Eva_Capture126671354](https://github.com/user-attachments/assets/4cb28938-1680-4771-959f-c00ede0c127a)
![Eva_Capture520946515](https://github.com/user-attachments/assets/c50bfc78-f6f2-4f77-bafb-e4c7263bca61)
![Eva_Capture409051989](https://github.com/user-attachments/assets/4728a768-7622-4609-ae17-8a8f98f331e5)

## Enable OAuth for the project

### Configure consent screen

![Eva_Capture682135149](https://github.com/user-attachments/assets/6e8d3a13-a8a3-40ac-b592-a92593ac1fd7)
![Eva_Capture1411240488](https://github.com/user-attachments/assets/ee08e342-9e42-4eec-a825-b8d631420732)
![Eva_Capture1805515536](https://github.com/user-attachments/assets/7aed5b1a-0322-4b4c-83ac-b718a75ffc80)
![Eva_Capture86945698](https://github.com/user-attachments/assets/dc13d1be-697f-466e-9e47-8fe60b640ec9)

### Create OAuth client

![Eva_Capture2015716221](https://github.com/user-attachments/assets/ccf5df27-7872-400f-acd3-6f890a1db151)
![Eva_Capture970863727](https://github.com/user-attachments/assets/63ae88c0-a932-4cb0-a7f7-d6e9e743ae17)
![Eva_Capture226037933](https://github.com/user-attachments/assets/385ca0ed-b9d9-4dd5-89d1-c50a2601d727)
![Eva_Capture827749944](https://github.com/user-attachments/assets/dae5a7da-7d2f-4db1-830f-f0a5f4cc8c0c)
![Eva_Capture21678921](https://github.com/user-attachments/assets/98939fd0-53dc-4611-b100-c2df03c3e5fa)

### Check if the OAuth client is linked to the **Google Secrets API**

![Eva_Capture1575661100](https://github.com/user-attachments/assets/80071a1e-caf2-4776-8a81-21fe8e0eb3f7)
![Eva_Capture1943723715](https://github.com/user-attachments/assets/9f219699-4e70-46c8-9f37-e774fb9045ec)

# Configure the server configuration file (appsettings.json / appsettings.Development.json)

The configurations are loaded into the application at start-up. Any configuration updated or inserted into the configuration file requires the application to be restarted to be processed by the application.

## Setting up Google Secrets manager OAuth

In order for the server application to connect and extract values from the **Google Secret** manager API, the authentication must be set up with OAuth and the default application must be selected.

### Download Google Cloud Console

#### Linux

```
# Update the apt repository packages
sudo apt update

# Install HTTPS, SSL, and API request packages
sudo apt-get install apt-transport-https ca-certificates gnupg curl

# Install the Google Cloud console public key
curl https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo gpg --dearmor -o /usr/share/keyrings/cloud.google.gpg

# Unpack the Google Cloud public key console archive, add it to the environment variables, and install its distribution
echo "deb [signed-by=/usr/share/keyrings/cloud.google.gpg] https://packages.cloud.google.com/apt cloud-sdk main" | sudo tee -a /etc/apt/sources.list.d/google-cloud-sdk.list

# Install the Google Cloud console CLI
sudo apt-get update && sudo apt-get install google-cloud-cli
```

#### Windows

```
# Install the Google Cloud CLI installer
(New-Object Net.WebClient).DownloadFile("https://dl.google.com/dl/cloudsdk/channels/rapid/GoogleCloudSDKInstaller.exe", "$env:Temp\GoogleCloudSDKInstaller.exe")

& $env:Temp\GoogleCloudSDKInstaller.exe
    
```

After the download is completed, run the CLI installer to install the **Google Cloud CLI** on your system.

### Setting up authentication with OAuth


```
# Initialise the Google Cloud Console
gcloud init

gcloud auth application-default login
```

Initialise the application and set up the credentials to be used by the Google Secret Manager default configuration for the server application to be able to extract secrets with the **Google Secrets** manager API.



## Enabling the Google Secrets manager

By enabling the Google Secrets manager in the server's configuration file all the passwords and keys will be extracted from the **Google Secret** manager API, and all the passwords and keys (if any) stored in the configuration file will be ignored. To enable/disable secure secret management modify the field shown bellow in the server configuration file accordingly.

```
 "use_google_secrets": false,
...
```

<br/>
<br/>

## Setting up the AES encryption key Google Secret 

### Initiate the secret

Create a secret and either copy and paste the contents of the **aes_key.json** file or upload the file to be used as the secret's value

![Eva_Capture527134247](https://github.com/user-attachments/assets/b4ab36d4-5459-4045-aa0a-aa6864d9efe5)

![Eva_Capture1780602604](https://github.com/user-attachments/assets/283e5911-dd64-440f-8acb-b95c80d79054)

### Remove the key from the application's directory

Either delete the **aes_key.json** file or move it on the cloud to ensure attackers do not have access to the file encryption key.

### Add the secret URL

Add the Google Secret URL by modifying the field below within the server configuration file.

```
  "aes_encryption_key_secret_url": "!!! REPLACE WITH SECRET URL !!!",
```

### Set up the secret version

Add the Google Secret version by modifying the field below within the server configuration file. Secret versions are values associated with the secret. Each time you upload a value within the secret manager, the new value is marked with a version that is the value of the previous version +1.

```
  "aes_encryption_key_version": "1",
```

<br/>
<br/>
<br/>
<br/>


## Setting up the server salt Google Secret 

### Initiate the secret

Create a secret and use a random string as its value to be used as the salt.

![Eva_Capture527134247](https://github.com/user-attachments/assets/b4ab36d4-5459-4045-aa0a-aa6864d9efe5)

![Eva_Capture1568411600](https://github.com/user-attachments/assets/4027b2e1-ab10-4621-a2c1-633191e6caa0)

### Remove the existing data from the configuration file

Ensure that the field displayed below does not contain the secret value to prevent attackers from gaining access to it.

```
  "smtp_password": "",
```

### Add the secret URL

Add the Google Secret URL by modifying the field below within the server configuration file.

```
  "smtp_password_secret_url": "!!! REPLACE WITH SECRET URL !!!",
```

### Set up the secret version

Add the Google Secret version by modifying the field below within the server configuration file. Secret versions are values associated with the secret. Each time you upload a value within the secret manager, the new value is marked with a version that is the value of the previous version +1.

```
  "smtp_password_secret_version": "1",
```

<br/>
<br/>
<br/>
<br/>

## Setting up the Firebase admin token Google Secret 

### Initiate the secret

Create a secret and use the Firebase admin token as its value

![Eva_Capture527134247](https://github.com/user-attachments/assets/b4ab36d4-5459-4045-aa0a-aa6864d9efe5)

![Eva_Capture1982934493](https://github.com/user-attachments/assets/7945b118-ceae-41ed-b03b-993ea201a0b2)

### Remove the existing data from the configuration file

Ensure that the field displayed below does not contain the secret value to prevent attackers from gaining access to it.

```
...
 "firebase_admin_token": "",
...
```

### Add the secret URL

Add the Google Secret URL by modifying the field below within the server configuration file.

```
  "firebase_admin_token_secret_url": "!!! REPLACE WITH SECRET URL !!!",
```

### Set up the secret version

Add the Google Secret version by modifying the field below within the server configuration file. Secret versions are values associated with the secret. Each time you upload a value within the secret manager, the new value is marked with a version that is the value of the previous version +1.

```
  "firebase_admin_token_secret_version": "1",
```

<br/>
<br/>
<br/>
<br/>

## Setting up the MySQL password Google Secret 

Create a secret and use the Firebase admin token as its value

![Eva_Capture527134247](https://github.com/user-attachments/assets/b4ab36d4-5459-4045-aa0a-aa6864d9efe5)

![Eva_Capture2040699542](https://github.com/user-attachments/assets/8a14e0c3-5de7-4fc2-bc0e-66fe5365f74f)

### Remove the existing data from the configuration file

Ensure that the field displayed below does not contain the secret value to prevent attackers from gaining access to it.

```
...
"mysql_user_password": "",
...
```

### Add the secret URL

Add the Google Secret URL by modifying the field below within the server configuration file.

```
  "mysql_user_password_secret_url": "!!! REPLACE WITH SECRET URL !!!",
```

### Set up the secret version

Add the Google Secret version by modifying the field below within the server configuration file. Secret versions are values associated with the secret. Each time you upload a value within the secret manager, the new value is marked with a version that is the value of the previous version +1.

```
  "mysql_user_password_secret_version": "1",
```

<br/>
<br/>
<br/>
<br/>

## Setting up the SMTP password Google Secret

Create a secret and use the Firebase admin token as its value

![Eva_Capture527134247](https://github.com/user-attachments/assets/b4ab36d4-5459-4045-aa0a-aa6864d9efe5)

![Eva_Capture285780250](https://github.com/user-attachments/assets/fab58305-3efa-4d4e-9bd5-894768375878)

### Remove the existing data from the configuration file

Ensure that the field displayed below does not contain the secret value to prevent attackers from gaining access to it.

```
...
  "smtp_password": "",
...
```

### Add the secret URL

Add the Google Secret URL by modifying the field below within the server configuration file.

```
  "smtp_password_secret_url": "!!! REPLACE WITH SECRET URL !!!",
```

### Set up the secret version

Add the Google Secret version by modifying the field below within the server configuration file. Secret versions are values associated with the secret. Each time you upload a value within the secret manager, the new value is marked with a version that is the value of the previous version +1.

```
  "smtp_password_secret_version": "1",
```

<br/>
<br/>
<br/>
<br/>

## Setting up the custom server certificate password Google Secret

Create a secret and use the Firebase admin token as its value

![Eva_Capture527134247](https://github.com/user-attachments/assets/b4ab36d4-5459-4045-aa0a-aa6864d9efe5)

![Eva_Capture555786997](https://github.com/user-attachments/assets/c7e1ad3c-0fa0-4872-a30b-6d7fdeba3669)

### Remove the existing data from the configuration file

Ensure that the field displayed below does not contain the secret value to prevent attackers from gaining access to it.

```
...
"custom_server_certificate_password": "",
...
```

### Add the secret URL

Add the Google Secret URL by modifying the field below within the server configuration file.

```
  "custom_server_certificate_password_secret_url": "!!! REPLACE WITH SECRET URL !!!",
```

### Set up the secret version

Add the Google Secret version by modifying the field below within the server configuration file. Secret versions are values associated with the secret. Each time you upload a value within the secret manager, the new value is marked with a version that is the value of the previous version +1.

```
  "custom_server_certificate_password_secret_version": "1",
```








