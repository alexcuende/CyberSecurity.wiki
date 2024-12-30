![image](https://github.com/user-attachments/assets/72fe2cbb-21bb-473f-a725-1b149a633bda)
We start deploying the machine:
 
![image](https://github.com/user-attachments/assets/c2bb68d2-2713-4b67-8c44-7cb971992966)

After we deploy the machine, we proceed with a ping to check the connection, and the scan of open ports to check for vulnerabilities.
 
![image](https://github.com/user-attachments/assets/502b301c-73ce-4cb2-a4c3-e201fd2e3358)

As we can appreciate the only two open ports available are number 22, in charge of ssh service and port 80, in charge of http. Since port 80 is open, we open the browser and check the page. 
 
![image](https://github.com/user-attachments/assets/2df1a6d2-2b64-46f8-9aff-f3f1184a4110)

As we can see, there’s an image, so we just download it using wget.
 
![image](https://github.com/user-attachments/assets/72b41c22-b491-45a3-ad6f-74d341c39f1a)

(We know that it’s name is imagen.jpeg, using ctrl + u)
 
![image](https://github.com/user-attachments/assets/d248eb6e-127f-448c-9db3-50df5651c489)

You can also click on the image and do it. But using the command line seems more professional. After we got the image, we just use exiftool.
 
![image](https://github.com/user-attachments/assets/7c172760-30a3-43d8-a2ab-e95b2130d0ce)

We got an user, let’s try by brute force.
 
![image](https://github.com/user-attachments/assets/f010fb72-1c19-43c5-8fef-4476011c42fc)

We found a password, let’s enter by the port 22, with that user and password.
 
![image](https://github.com/user-attachments/assets/b89ae112-d4f6-4c3b-8408-57dc5bec7e38)

We’re in, so let’s escalate privileges to be user root.
![image](https://github.com/user-attachments/assets/75fda920-b94c-4975-bd2f-30b00765a14d)
