![Apache server](https://github.com/user-attachments/assets/7e86068c-08d7-4900-9da7-51f9a847cc2d)

# Setting up the server application

## Enabling reverse-proxy (server_settings.json)

To enable/disable reverse-proxy modify the field mentioned below within the server's configuration file

```
  "is_reverse_proxy": false,
```

## Setting up allowed host names (appsettings.json)

Add or remove allowed host names that the server's kestrel service is allowed to process requests to and from. Do not remove the **localhost** host name, as this is the host name that is used for the reverse proxy. You have to add the host name origin of the web address of your website. If your website is ```https://cool.web-server.com```, the host origin that has to be added is ```cool.web-server.com```.

```
  "AllowedHosts": "cool.web-server.com;localhost",
```


# Setting up Apache Server

## Installing Apache Server

### Windows

Go to the [Apache Lounge](https://www.apachelounge.com/download/) and download the appropriate Windows binaries.

### Linux

```
sudo apt update

sudo apt install apache2
```

## Generating a CSR (Certificate Singing Request) for your domain name using OpenSSL

## Formatting the domain name SSL certificates

## Enabling the Apache modules

## Setting up the website Apache reverse-proxy






