![Apache server](https://github.com/user-attachments/assets/7e86068c-08d7-4900-9da7-51f9a847cc2d)

# Setting up DNS (Domain Name Service)

**DNS** is a protocol used to associate web address to IP addresses, thus making all the requests made to the specified web address go to its associated IP address. Look at the namespace provider's configurations and search for the DNS settings. Afterwards, create an **A record** with your web address as the start point, and your server's IP address as the destination. The DNS registration can take up to 48 hours, so configure the **DNS** record carefully.

# Setting up the server application

## Enabling reverse-proxy (appsettings.json / appsettings.Development.json)

To enable/disable reverse-proxy modify the field mentioned below within the server's configuration file

```
  "is_reverse_proxy": false,
```

## Setting up allowed host names (appsettings.json / appsettings.Development.json)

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

Because **Apache Server** will be used to perform reverse-proxy to the server application, and also because the server application uses **Web Sockets** to allow clients to connect to the server, web socket modules and proxy modules have to be enabled on **Apache Server**. This is done using the **a2enmod** utility which stands for **Apache2 Enable Module**.

```
sudo a2enmod proxy
sudo a2enmod proxy_wstunnel
sudo a2enmod proxy_http
sudo systemctl restart apache2
```

## Setting up the website Apache reverse-proxy

### Verify on which address the server application is running

![ThetaFTP running](https://github.com/user-attachments/assets/d376dbd9-1e10-48fd-a152-ea9c6bf03bb5)


### Create the reverse-proxy website configuration

Go to the available websites folder in ```C:\Program Files\Apache Software Foundation\Apache2.2\conf\``` on Windows, or ```/etc/apache2``` on Linux and create your website's configuration file (e.g. ```YourWebsiteName.conf```). Within it copy the configuration below. The configuration below is redirecting all the HTTP requests made on port 80 to the website, to TLS/SSL encrypted HTTPS connections at port 443. Then, **Apache Server** will use the public certificate generated earlier to perform encryption tasks during the TLS/SSL handshake, and the private certificate generated with the **CSR** to perform decryption tasks during the SSL/TLS handshake. In the configuration file below replace ```localhost:5000``` with the origin of the address where the server application is running locally.


```
<VirtualHost *:80>
        # Name of the server admin
        ServerAdmin webmaster@localhost

        # Location of the website's directory to pass the requests too
        DocumentRoot /var/www/html


        # Available loglevels: trace8, ..., trace1, debug, info, notice, warn,
        # error, crit, alert, emerg.
        # It is also possible to configure the loglevel for particular
        # modules, e.g.
        #LogLevel info ssl:warn

        ErrorLog ${APACHE_LOG_DIR}/error.log
        CustomLog ${APACHE_LOG_DIR}/access.log combined

        # Redirect all the requests made on port 80 to the address of your website over TLS/SSL 
        Redirect permanent / https://your-website-address.org
</VirtualHost>

<VirtualHost _default_:443>
        # Name of the server admin
        ServerAdmin webmaster@localhost

        # The CN of your website
        ServerName your-website-address.org

        # Allow proxy requests
        ProxyRequests       On
        
        # Preserve the address of the proxy host
        ProxyPreserveHost   On

        # Pass the Web-Socket and HTTP based requests to the server application's IP address.
        # Replace `localhost:5000` with the origin of the web address where the server 
        # application is running locally.
        ProxyPassMatch      ^/_blazor/(.*) http://localhost:5000/_blazor/$1
        ProxyPass           /_blazor ws://localhost:5000/_blazor
        ProxyPass           / http://localhost:5000/
        ProxyPassReverse    / http://localhost:5000/

        # The path to the public certificate created from all the intermediary and non-intermediary certificates
        SSLCertificateFile /etc/apache2/theta-drive-certs/public-cert.crt

        # The path to the private key used to create the CSR
        SSLCertificateKeyFile /etc/apache2/theta-drive-certs/private.key

        ErrorLog ${APACHE_LOG_DIR}/error.log
        CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
```

# Start the website reverse-proxy config

To load the site config, the configuration must be enabled with the **a2ensite** utility, which stands for **Apache2 Enable Website**, and then restarting the **Apache Server**. When the service will restart, the user will be prompted to enter the password of the **private certificate** file used to generate the **CSR**.

## Linux
```
sudo a2ensite YourWebsiteName.conf
sudo systemctl restart apache2
```

## Windows
```
a2ensite YourWebsiteName.conf
apache -k restart
```









