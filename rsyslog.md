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