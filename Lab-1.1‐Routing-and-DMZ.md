![rw01](https://github.com/user-attachments/assets/5b23b61e-abab-4af8-b7c1-e780204e324e)

* Edit the ip address

![rw02](https://github.com/user-attachments/assets/3092d36f-5932-4b55-8993-44bba9bac055)

* edit the network adapters in the edit settings in vcenter

![rw04](https://github.com/user-attachments/assets/4800dd02-9211-4790-928f-afac0478c37b)

* add user and set the password

![FW1](https://github.com/user-attachments/assets/de6af14d-1933-4bb5-97a4-1dcdd34ae643)

* Go into the vm settings and add the network adapters and their network

![fw2](https://github.com/user-attachments/assets/5a4114b2-d33a-4950-81e4-f800a7a52fff)

* configures and changes the hostname of the computer

![fw3](https://github.com/user-attachments/assets/204b94a9-75bd-4c48-ab75-05415d876759)

* while still in configure run this command if any of the ethernets are assigned

![fw4](https://github.com/user-attachments/assets/379706cd-dbe0-46b9-9141-150ccb96315a)

* while in configure, run these commands to assign those ip to those addresses, make sure they are in the order of the vm settings network adapters

![fw5](https://github.com/user-attachments/assets/578e9703-22ef-477a-8982-22ea1966c1f4)

* run this command to add the description to the ethernet ports, do all and change command accordingly

![fw6](https://github.com/user-attachments/assets/aa745f4b-7908-475b-ac7c-ff1839aaac49)

* sets gateway and dns

![fw8](https://github.com/user-attachments/assets/12b8ab05-a351-414d-87ed-929cdd0d31d4)

* allows for nat forwarding

![fw7](https://github.com/user-attachments/assets/e69fa575-f166-4909-b516-1eace8e49556)

* allows for dns forwarding

![web1](https://github.com/user-attachments/assets/6c56546f-e626-44fe-a5ee-942765c160af)

* edit settings in vcenter

![web2](https://github.com/user-attachments/assets/a7945fa3-5e00-470c-997c-70b4b6e31d3b)
![web3](https://github.com/user-attachments/assets/6eab4945-0e95-4abe-a07c-040e70826a58)

* using nmtui edit the ip address and hostname

![web4](https://github.com/user-attachments/assets/e1d738c9-f463-4f75-af0d-3ef7c840bcb5)

* add user and set password and give privileges(works on CentOS boxes)

![log1](https://github.com/user-attachments/assets/5becdad7-587e-4ee2-af82-cefabf049bb4)

* edit the settings in vcenter

![log2](https://github.com/user-attachments/assets/e435b4fe-d5f6-40ac-910a-b5ddf210cc6f)

![log3](https://github.com/user-attachments/assets/b1986508-73b2-486f-994c-3d89abd1a510)

* set hostname and ip addresses in nmtui

![http1](https://github.com/user-attachments/assets/4868f36d-f252-403c-819e-b613e1ed2d9c)

* installs apache

![http2](https://github.com/user-attachments/assets/41195e08-c38e-42f2-b586-6b569f65ebb8)
![http3](https://github.com/user-attachments/assets/40ab062a-f7f0-4194-9e7b-9fb834d87825)

* opens the ports 443 and 80 and reloads the firewall


![http5](https://github.com/user-attachments/assets/91be51bf-16e8-4d87-aeb0-37550d9b5353)

* in rw01, go to the top arrows that pointing away, edit connections, ivp4 and routes click add new, and set address to our dmz network(.0), the subnet to /49 and the gateway to our wan

![http4](https://github.com/user-attachments/assets/964b812b-51bd-4a65-91b2-30499b36fff8)

* save that new one and the edit the ipv4 settings, where address is rw01, netmask is 24, and gateway

![log1](https://github.com/user-attachments/assets/c8abcaba-d349-4880-a465-e006bd627f5a)

* installs rsyslog, works on both log and web

![log2](https://github.com/user-attachments/assets/b1f39057-dfe3-47ff-ad28-6745236ad365)

* allows for the port 512 to be used in both udp and tcp

![log3](https://github.com/user-attachments/assets/c8b91e63-36d1-4e24-93b4-532b52018a4f)

* reloads the firewall to allow the ports

![log4](https://github.com/user-attachments/assets/06e9e726-0364-4992-b26e-298eee77b612)
![{9A0E4344-4587-4C9F-8787-9CFB5DB151A5}](https://github.com/user-attachments/assets/47139fe3-376b-458c-a325-992bdcfb0f4d)

* edits the rsyslog.conf file, ran sudo nano /etc/rsyslog.conf and uncommented those 4 lines to use the port 514

![log5](https://github.com/user-attachments/assets/d763594f-b277-4fbc-bc83-b4f9c0b7266f)

* reloads rsyslog

![log6](https://github.com/user-attachments/assets/91541ce4-d682-4319-af2d-42f30cbeaf59)

* on web01, add this line in a new file to allow the rsyslog to work, install the same way if not installed, and start or check status using, systemctl restart(status) rsyslog

![log7](https://github.com/user-attachments/assets/a6f98c70-abed-4332-989d-ab77ad2a6ade)

* run this command to send a log to log01

![log8](https://github.com/user-attachments/assets/cfe67e5a-78ff-436c-9bc6-ed413d0ca14b)

* run this command and verify it worked
 

