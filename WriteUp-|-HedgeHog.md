 
![image](https://github.com/user-attachments/assets/fc7d0788-68a2-4502-8865-926cefcd9a41)

We start deploying the machine:
 
![image](https://github.com/user-attachments/assets/b3856f12-f29f-4767-a819-fbf4cb5dc8a6)

After we deploy the machine, we proceed with a ping to check the connection, and the scan of open ports to check for vulnerabilities.
 
![image](https://github.com/user-attachments/assets/214e3db0-08b7-4a09-87e4-36267153b3aa)

As we can appreciate the only two open ports available are number 22, in charge of ssh service and port 80, in charge of http. Since port 80 is open, we open the browser and check the page. 
 
![image](https://github.com/user-attachments/assets/55f11093-510d-42ba-b344-bea352d46740)

We see that there’s a word wrote that says tails. We assume that tails is a valid username so we just try to break it using brute force with hydra and the dictionary rockyou. 
 
![image](https://github.com/user-attachments/assets/726c1370-43e0-4f5c-bd2d-5f6010c86060)

As we see, we are not getting an immediate response, and we will not get it because there’s a trick. As the proper name says, you’ll need to start by the tail of the dictionary to arrive to the password faster. To do that, we use 
 
![image](https://github.com/user-attachments/assets/f4987cbc-fd8f-4d32-9aa9-e53b47ad1a1c)

After checking the passwords list, we see that there exists a space in them. (To check use nano invertido.txt).
To solve this, we use  
![image](https://github.com/user-attachments/assets/d545dc75-7306-447a-b224-1bccf7862d00)

which will change the spaces for a non-space there. And then we just run the brute force method but with this dictionary.
 After almost no time we find the password for that username.
 
![image](https://github.com/user-attachments/assets/323e88ac-fcfe-4360-9666-8775fcafe467)

So, we just try to enter.
 
![image](https://github.com/user-attachments/assets/067d29d9-e803-4cf3-81f0-9dbed2e5943b)

We encounter an error, but it says also how to remove it that is using the command ssh-keygen -f “/root/.ssh/known_hosts” -R “172-17.0.2”
 
![image](https://github.com/user-attachments/assets/41d5947f-2067-41d0-86ee-5c11110f3a64)

As we can see, we are in but as tails, so we want to escalate privileges to gain access as root.
 
![image](https://github.com/user-attachments/assets/ed1cae20-e432-45d4-804a-dc3123aee1ef)
