![2 2-1](https://github.com/user-attachments/assets/f57c79a4-e9d3-4aa4-9448-d4f5f249fa98)

* set network adapter to LAN in settings in vcenter

![2 2-2](https://github.com/user-attachments/assets/a65f4ce6-1c66-4eed-9bc2-df906c0c282e)

* set the ip address and routes in netplan

![2 2-3](https://github.com/user-attachments/assets/2a94edc1-29b6-4186-9b80-7068cace4dba)

* use nmtui to change hostname

![2 2-4](https://github.com/user-attachments/assets/8825770f-058f-481e-aadb-bdd2e6293b44)

* change password for champuser, created a new account and gave it priviledges

![2 2-5](https://github.com/user-attachments/assets/b465318a-5346-44a4-a8ca-431196b0ad52)

* allows for NAT Forwarding for LAN, missing: set service dns forwarding allow-from 172.16.150.0/24

![2 2-6](https://github.com/user-attachments/assets/70e12607-b659-4382-8988-ee70256ce536)

* Sets DNS Listening Address

![2 2-7](https://github.com/user-attachments/assets/2d2ae844-3b7c-4aa7-afe8-1549ea98e669)

* generates a ssh key and moves the key to log01 to allow for ssh without needing a password

![2 2-8](https://github.com/user-attachments/assets/f2df4dc1-5b04-4e71-a4fd-2677b3329d1e)

* comment out module load and input under udp syslog reception and tcp syslog reception

![2 2-9](https://github.com/user-attachments/assets/4314f91e-4e5f-4f82-8231-cc373f14ce6e)

* cd into /etc/rsyslog.d and run wget https://raw.github.com/gmcyber/sec350-share/main/03-sec350.conf

![2 2-10](https://github.com/user-attachments/assets/99f7714d-4704-4a5d-adfc-4e05ee3c56e6)

* restart rsyslog

![2 2-11](https://github.com/user-attachments/assets/dc39efdb-35c3-4d9e-bf7e-9739ca197eb0)

* send a logger to test 

![2 2-12](https://github.com/user-attachments/assets/eaacbb6e-a6dc-43fb-a9d8-5d409fd05d16)

* run this command and it shows the test worked

![2 2-13](https://github.com/user-attachments/assets/9bc98963-7146-47de-9fff-6d37ce3773ee)

* create this file in web and add this

![2 2-14](https://github.com/user-attachments/assets/d4dff334-b5f9-4f59-b20d-e1b12b2c0374)

* create failed ssh logs by failing to login and then ssh into log01 and go to the directory and the check the sshd log

![2 2-15](https://github.com/user-attachments/assets/876d8486-d543-4a20-bbb9-4bb9771f88fa)

* go to firewall and add the syslog host

![2 2-16](https://github.com/user-attachments/assets/a875869c-5002-40e0-9170-707791651c5b)

* on log move the repo to copy it

![2 2-17](https://github.com/user-attachments/assets/43860de2-d704-4f54-a3b8-8d24aa2b3c8d)
![2 2-18](https://github.com/user-attachments/assets/35eacf69-8a58-4e05-ba55-879868960666)

* nano into this file and add this code

![2 2-19](https://github.com/user-attachments/assets/f8bd008b-aecc-4777-9b7c-48ab3700dd5a)

* clean yum and make a cache

![2 2-20](https://github.com/user-attachments/assets/63b2a14e-8acc-4bdc-a869-b3703b764c9a)

* install tree

![2 2-21](https://github.com/user-attachments/assets/25ac5e6b-ebab-4632-9675-4d084cddb0d6)

* fail logging into fw01 in ssh

![2 2-22](https://github.com/user-attachments/assets/e6ae9035-22fd-49f5-96ab-b135e64b0aa6)

* succeed into ssh, become root and run tree in the /var/log/remote-syslog and should see a sshd log

![32 2-22](https://github.com/user-attachments/assets/e4156df1-fbb0-41e2-a48c-38c4b75e20c6)

* cat that sshd log and you should see those failed ssh logs