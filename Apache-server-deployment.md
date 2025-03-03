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

Your namespace provider will ask you to provide a **CSR** in order to generate and install an **SSL** certificate on your website. A **CSR** is a document used to create a public key certificate (client certificate) and transitive certificates (certificate chain certificates) that will complement the public key certificate to make the certificate as a whole valid and secure, based on a private key.

```
# Generate a Certificate Singing Request and a Private Key
openssl req -out CSR.csr -new -newkey rsa:2048 -keyout privatekey.key
```

During the certificate generation you will be prompted to set multiple values. The two most important values are the **certificate password** and the **CN** (Common Name) attribute. The **CN** is the root origin of your website. For example if your website is ```https://cool-net.com``` your **CN** is ```cool-net.com```. If the **CN** entered is not valid, the website will not be able to perform any TLS/SSL encryption operations on your website.

## Formatting the domain name SSL certificates

Once your namespace provider generated and installed the SSL certificates on your website, they will either prompt you to download the certificates or email them to you directly. Once you received the certificates combine all the certificates that you received into one public certificate.

### Windows
```
# CMD
type RootCert.crt IntermediaryCert1.crt IntermediaryCert2.crt OtherCert.crt >> public-cert.crt
```

### Linux
```
cat RootCert.crt IntermediaryCert1.crt IntermediaryCert2.crt OtherCert.crt >> public-cert.crt
```


## Enabling the Apache modules



## Setting up the website Apache reverse-proxy






