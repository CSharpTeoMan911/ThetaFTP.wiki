# Setting up Gmail account for SMTPS

In this configuration instruction, Gmail is used as the SMTP provider. You can use the steps shown below with other SMTP service providers.

## Set two-step verification

In order to use SMTPS with your specified Gmail account, you must enable two-step verification on your Google Account.

![Eva_Capture490642751](https://github.com/user-attachments/assets/b8fb239b-2586-42e1-84ee-f3cea182224f)

![Eva_Capture1871813544](https://github.com/user-attachments/assets/daf4af6d-b18b-40d1-86d9-a11574f69b2f)

## Set app password

You must create an application that is linked to your Google account and save the generated password, to use it for authentication for SMTP.

![Eva_Capture347510548](https://github.com/user-attachments/assets/84c82506-4ada-4497-b219-1c42ddc0da3f)

![Eva_Capture1833852720](https://github.com/user-attachments/assets/db6e08a2-b1ae-4ddc-be47-44d6f017a4ef)


# Configure the server configuration file (server_settings.json)

The configurations are loaded into the application at start-up. Any configuration updated or inserted into the configuration file require the application to be restarted to be processed by the application.

## Enable two-step authentication

The server comes pre-configured not to use two-step authentication by default. To enable/disable two-step authentication, modify the field below.

```
...
  "twoStepAuth": false,
...
```

## Configure the email used by the SMTP service

To configure the email address used by the server for SMTP, modify the field below in the configuration file.

```
...
  "smtp_email": "!!! REPLACE WITH SMTPS EMAIL ADDRESS !!!",
...
```

## Configure the password of the email used by the SMTP service

To configure the password of the email address used by the server for SMTP, modify the field below in the configuration file.

```
...
  "smtp_password": "!!! REPLACE WITH SMTPS EMAIL PASSWORD !!!",
...
```

## Configure the SMTP service server address

The server is pre-configured to use the Gmail SMTP service server address by default. To configure the SMTP service server address, modify the field below in the configuration file.

```
...
  "smtp_server": "smtp.gmail.com",
...
```

## Configure the SMTP service port

The server is pre-configured to use the 587 port by default. This port is used by Gmail to perform SMTP operations using TLS encryption. Do not enable SSL if this port is selected for the Gmail SMTP service. To configure the SMTP port number, modify the field below in the configuration file.

```
...
  "smtp_port": 587,
...
```

## Configure the SMTP service to use SSL

If SSL encryption is prefered, this can be enabled/disabled by modifying the field below. You must follow the SMTP service provider's instructions regarding what port number must be used and what properties that port number provides.

```
...
  "smtp_use_ssl": false, 
...
```
