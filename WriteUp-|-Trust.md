![image](https://github.com/user-attachments/assets/790d5b65-73be-4f85-8314-45cc838522ab)
We start deploying the machine:
 
![image](https://github.com/user-attachments/assets/193db509-28dd-4e95-b37f-937fa0e40872)

After we deploy the machine, we proceed with a ping to check the connection, and the scan of open ports to check for vulnerabilities.
 
![image](https://github.com/user-attachments/assets/073f0eb0-3dee-4542-a103-aedac2cd52b8)

The open ports are 22 and 80, so let’s try in the http.
 
![image](https://github.com/user-attachments/assets/3eb21ea8-60df-4da7-831b-54a41e46323c)

Nothing there, let’s try with gobuster if we’re able to find other pages.
 
![image](https://github.com/user-attachments/assets/077fea4c-b9fc-4999-90f3-ab811db17ff6)

We found secret.php, so we open it.
 
![image](https://github.com/user-attachments/assets/29ccf594-db91-4711-9cec-6f47534d3776)

There’s this message, it seems that there’s an user called Mario, so let’s try brute force with hydra.
 
![image](https://github.com/user-attachments/assets/fa118304-08ff-441a-a756-0c5c5e26cb67)

We found the password chocolate, so let’s enter.
 
![image](https://github.com/user-attachments/assets/5c164377-38cb-438d-ace1-21b3b09f8a9b)

Error, but in the same message how to fix it.
ssh-keygen -f '/root/.ssh/known_hosts' -R '172.18.0.2
And after apply this command, just try again to enter.
 
![image](https://github.com/user-attachments/assets/3d4d7275-560b-4340-87a6-7939c9e504a7)

We’re in but as Mario, so let’s escalate privileges to be root.
 
![image](https://github.com/user-attachments/assets/e6de4af7-f9df-44ec-8202-f7199c62cbd8)
![image](https://github.com/user-attachments/assets/867d57ac-9611-461c-8258-3fd0200c5eb1)
![image](https://github.com/user-attachments/assets/af29ac14-a01e-44d2-8c23-24df7ffddfea)


