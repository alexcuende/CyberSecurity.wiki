 
![image](https://github.com/user-attachments/assets/f1538988-4a56-493e-8f05-910f383c4fc6)

We start deploying the machine:
 
![image](https://github.com/user-attachments/assets/34b1e808-17be-4454-bcd1-56db2a1a7c14)

After we deploy the machine, we proceed with a ping to check the connection, and the scan of open ports to check for vulnerabilities.
 
![image](https://github.com/user-attachments/assets/4bab0908-07ae-419b-abf8-fe39a59f2053)

As we can appreciate, the only open port is the number 21, the one that oversees file transfer protocol (ftp). We need more information, so we check the version of this protocol and check if that version is exploitable.
 
![image](https://github.com/user-attachments/assets/bb1a6052-ea9d-4a75-b947-26cd1161a25b)
 
We see that the version is the vsftpd 2.3.4, we check in GitHub if there’s any known exploit.

![image](https://github.com/user-attachments/assets/90ad3d75-4328-4be9-a66a-b5cb729b3c78)

We found the exploit, so we just follow the steps that are in it.
 
![image](https://github.com/user-attachments/assets/3a90f81a-65e4-4525-87de-13ca15f791b1)

And as we can see, we are in, and we are there as user root.
