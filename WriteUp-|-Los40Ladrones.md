![image](https://github.com/user-attachments/assets/550d1ec1-7ee3-4af5-a708-a3ef185309ac)

We start deploying the machine:
 
![image](https://github.com/user-attachments/assets/4c7e93dc-648f-468d-917f-73a2c1e6d6d8)

After we deploy the machine, we proceed with a ping to check the connection, and the scan of open ports to check for vulnerabilities.
 
![image](https://github.com/user-attachments/assets/fe430b99-93ea-411f-8de8-5c1f948b8189)

As we can see the only open port is the 80, so let’s check.
 
![image](https://github.com/user-attachments/assets/0dbcf7bd-309b-43b1-90e5-78b90f3b3e50)

Default apache2 page. Nothing interesting. Let’s scan with gobusters what possible subpages are.
 
![image](https://github.com/user-attachments/assets/b7ae1629-4d93-4422-8fe8-baa1be7f9cb5)

We found qdefense.txt, let’s take a look.

![image](https://github.com/user-attachments/assets/d8c982dd-1d8b-41e0-a43b-9759e2b0e9dd)
 
In this domain, we found that there’s someone called toctoc that doesn’t know how to behave. So next step will be to try hydra with that name. But also we have three consecutive numbers 7000 8000 9000, that sounds tricky and a phone number +54 2933574639.
Let’s try hydra first.
I forgot that port 22 was closed, so we cannot try to enter by ssh at first, but those three numbers and the hint of knock before enter, remembered me of port knocking, something that we can try to open the port 22, and then perform hydra. Let’s do it.
 
![image](https://github.com/user-attachments/assets/04648817-f235-4fa5-929c-4840547761bf)

After performing this action, port 22 is open.
 
![image](https://github.com/user-attachments/assets/7bc29f5d-3ee9-46e1-81d7-8d5cef683c61)

Now, let’s try hydra.
 
![image](https://github.com/user-attachments/assets/b138a6c2-0362-496a-aa14-465a57aeaef2)

We found the password kittycat, so let’s enter and try to escalate privileges.
 
![image](https://github.com/user-attachments/assets/b18354b3-3a1f-4e7b-9950-9fab5c510bbf)
