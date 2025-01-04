![image](https://github.com/user-attachments/assets/daa6e2fb-9a17-4bdc-84dc-ac8e64b20dff)
We start deploying the machine:
 
![image](https://github.com/user-attachments/assets/becf7ad9-8836-4159-8bad-58bd03bbc533)

After we deploy the machine, we proceed with a ping to check the connection, and the scan of open ports to check for vulnerabilities.
 
![image](https://github.com/user-attachments/assets/13344eed-0ad2-4703-a499-dd33a0d40fb3)

Only open ports are 22, ssh, and 80, http. First let’s see what’s in the port 80.
 
![image](https://github.com/user-attachments/assets/4e6252c6-a731-4412-bd4b-c21be62ad7fa)

There’s a login page, so the first thing that we can think about is trying an injection SQL. Let’s try ‘OR 1=1 -- -
 
![image](https://github.com/user-attachments/assets/e4f69a8b-f02f-43cf-8c6c-de715ea1e6fb)

We entered, and now we know that there’s an user called Dylan, with password KJSDFG789FGSDF78.
So let’s enter.
 
![image](https://github.com/user-attachments/assets/d1e35bbe-2593-4cce-a22a-a39e475ad5da)

To solve this error just copypaste the line ssh-keygen…
 
![image](https://github.com/user-attachments/assets/e621c380-822f-4c0d-b1a4-8786fcb1fd81)

We’re in but as dylan, so let’s try to escalate. (Use GTFO bins)

![image](https://github.com/user-attachments/assets/55e5fbf1-ab7f-4660-a0d9-83301490d6e6)
