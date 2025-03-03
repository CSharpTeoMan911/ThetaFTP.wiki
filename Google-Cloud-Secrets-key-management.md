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

# 

