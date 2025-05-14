## Password hashing

Hashing passwords give extra security to server applications. This procedure is strengthening the security by passing the password string through a mathematical function called a **Hash**. The **Hash** is a one way function, meaning that to get back to the original data, the input must be guessed, hashed, and then compared with the output to validate if the input guessed is the same as the targeted value.

![Normal hashing procedure](https://github.com/user-attachments/assets/879e3577-e784-4a56-9279-b1ff99a0df9b)

## Password hashing using salting

The procedure that must be done by an attacker to gain the original password, is to guess randomly the input, hash it, and compare it with the targeted value, if it gains access to the database. It is a computationally expensive procedure, but it is feasible. To reduce the chances of an attacker to guess the password, salting is used. Salting will force an attacker to guess the password, as well as the string characters mixed with the password, as well as their position. This procedure makes password guessing impossible for an attacker.

![Salt hashing procedure](https://github.com/user-attachments/assets/50e29947-0887-44c4-aa72-a40afc46f195)

# Configure the server configuration file (appsettings.json / appsettings.Development.json)

The configurations are loaded into the application at start-up. Any configuration updated or inserted into the configuration file require the application to be restarted to be processed by the application.

## Set the salt string

The server comes pre-configured to use a salt string by default. It is recommended to input a random string to be used as the salt and this can be done by modifying the field below in the configuration file.

```
...
  "server_salt": "qwertry5teywer",
...
```



