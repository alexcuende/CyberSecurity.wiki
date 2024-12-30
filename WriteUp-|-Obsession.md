![image](https://github.com/user-attachments/assets/f0f86903-03b6-417a-aefd-872968d51bb6)
We start deploying the machine:
 
![image](https://github.com/user-attachments/assets/da952d97-5113-423b-acbd-48edc1129dac)

After we deploy the machine, we proceed with a ping to check the connection, and the scan of open ports to check for vulnerabilities.
 
![image](https://github.com/user-attachments/assets/86966f59-1e2f-4664-9478-386dcef66ace)

As we can appreciate the only three open ports available are number 21, in charge of file transfer protocol, number 22, in charge of ssh service and port 80, in charge of http. Let’s get more information about those ports.
  
![image](https://github.com/user-attachments/assets/c2aa58f7-2a65-4d4d-8ee7-a555e6e49b85)

With this information, we can see that there’s a website in port 80, let’s look.
 
![image](https://github.com/user-attachments/assets/119f3587-df9d-4b6a-9802-121b7a5efa79)

We saw a fitness web, in which one guy is promoting his services. If we take a close look at the page, there’s a form and contact information.
![image](https://github.com/user-attachments/assets/b8a48afa-59f9-47b9-b837-084e4e655fbc)

We can start thinking about how to upload a file that will let us enter or maybe about an injection SQL if there’s a login page, or even try to make a brute force attack with the contact information. But let’s keep looking at it, in this case pressing ctrl + u. 
 
![image](https://github.com/user-attachments/assets/f627a174-3b67-4eb0-9b0f-d0945d3bb1f2)

We found this message, that it’s a hint, saying that he’s using the same username for everything. So let’s try with the brute force.
 
![image](https://github.com/user-attachments/assets/4ecfa697-1e91-40eb-af12-95637c0b0323)

We found a password, let’s enter by port 22, with that user and password.
 
![image](https://github.com/user-attachments/assets/6eb44828-b44e-4d03-b38a-4dc2ab36e895)

We found an error, but in the same error, we have how to solve it, let’s solve it and try again.
 
![image](https://github.com/user-attachments/assets/0f041e07-39d9-42b5-9e14-766db512ba49)

We’re in, so let’s escalate privileges.
 
![image](https://github.com/user-attachments/assets/a5b96cbf-017a-4254-b058-2bfb4222a5ad)

After we find that russoski can execute that binary as root, we go to GTFObins to check what we can do.
 
![image](https://github.com/user-attachments/assets/5e15fdd3-2efa-4978-87b2-891397865815)

We just execute what says in the page, and we’re root.
![image](https://github.com/user-attachments/assets/8882cac4-b034-4ac9-9b71-c400d1d212fa)
