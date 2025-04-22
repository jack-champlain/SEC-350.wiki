**Port Forwarding**

* set nat destination rule 8 destination port 80
* set nat destination rule 8 inbound-interface eth0
* set nat destination rule 8 protocol tcp
* set nat destination rule 8 translation address 172.16.50.3
* set nat destination rule 8 translation port 80
* commit
* save

**SSH to Jump**
![image](https://github.com/user-attachments/assets/198726bd-24b0-4b28-964f-9f4b8d162db6)

**SSH Keygen**

* ssh-keygen -f C:\Users\jack\.ssh\JumpPasswordless
* C:\Users\jack\.ssh\JumpPasswordless.pub | ssh jack@10.0.17.114 "cat >> key"