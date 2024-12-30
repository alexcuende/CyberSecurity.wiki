![image](https://github.com/user-attachments/assets/a1786f6e-ee22-4037-9c26-558bda34c496)
We start deploying the machine:
 
![image](https://github.com/user-attachments/assets/2ac2c786-ca02-40ee-8449-1795a708078b)

After we deploy the machine, we proceed with a ping to check the connection, and the scan of open ports to check for vulnerabilities.
 
![image](https://github.com/user-attachments/assets/dddadf0c-0156-4bb8-a91f-b232984c41c5)

As we can appreciate the only two open ports available are number 22, in charge of ssh service and port 80, in charge of http. Since port 80 is open, we open the browser and check the page. 
 
![image](https://github.com/user-attachments/assets/5511436e-0b06-49fb-80a4-b3d4972eab48)

We see that is a blank page, so we press ctrl + u to check if there’s something hidden.
 
![image](https://github.com/user-attachments/assets/d2a417c2-43e6-4eee-9237-bca1e543da02)

We found a message. Since in the message is saying that Juan has left a important mail to Camilo, we can assume that those two names could be valid usernames, so we try with Camilo by brute force, using hydra and rockyou dictionary.
 
![image](https://github.com/user-attachments/assets/065da69a-6eb8-4175-977a-107d69226ec7)

We found the password for that username, so we just enter through the ssh.
 
![image](https://github.com/user-attachments/assets/11435932-850c-441e-8991-996b4dec19f0)

We encounter an error, but it says also how to remove it that is using the command ssh-keygen -f “/root/.ssh/known_hosts” -R “172-17.0.2”
 
![image](https://github.com/user-attachments/assets/3fd416c5-f6c1-4312-9d4e-5a96748836b1)

As we can see, we are in, but not as root, so we just need to escalate privileges.
 
![image](https://github.com/user-attachments/assets/b179716d-3972-42a4-bd5d-94836bde2700)

As we can see, there’s other users as Juan and Pedro, since we weren’t able to escalate using Camilo, we will check that mail that Juan sent, to see if there’s something that we can use.
 
![image](https://github.com/user-attachments/assets/6c775dc4-5d03-4621-b533-f247ae77944f)

We have found a password for Juan here, so let’s try with that user.
 
![image](https://github.com/user-attachments/assets/e69ff027-21c9-41e5-8594-1ebb161994b9)

We have found that Juan can execute a binary, so we go to gtfobins on the browser to check what we can do with that binary.
 
![image](https://github.com/user-attachments/assets/23dcda3c-b6c2-46af-b91b-00bc5983259d)

As we can execute sudo, we can escalate to be user root with this bin.
 
![image](https://github.com/user-attachments/assets/c76b9027-cbd0-44b3-a9dd-247f0d344750)

We execute the command, and as we can see, we escalated privileges to user root.
 
![image](https://github.com/user-attachments/assets/a6c0bcc5-c994-4587-a5a7-07be8856c31a)


