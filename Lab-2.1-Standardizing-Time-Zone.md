![2 1-1](https://github.com/user-attachments/assets/2cf83f98-5325-4bbc-9062-a0ecb3537b2c)
![2 1-8](https://github.com/user-attachments/assets/181379b0-3fa4-4438-b6c4-40e8ab750a73)

* When we run the logger and grep time1 it shows up but without the time log

![2 1-2](https://github.com/user-attachments/assets/818a8bd2-32f6-49c3-a46c-8c03b305b8d0)
![2 1-3](https://github.com/user-attachments/assets/adcd8349-abe1-4b37-b6fe-79e2ec0ad2d3)
![2 1-4](https://github.com/user-attachments/assets/b8162090-5f75-4f32-a637-1f3d5f971042)

* to fix this, we go into the /etc/rsyslog.conf file and comment out the line that talks about timezone, we do this on log, rw, and web

![2 1-5](https://github.com/user-attachments/assets/2111e3d3-de1b-435c-ab19-5f18cf0eedd8)
![2 1-6](https://github.com/user-attachments/assets/d390b1d8-9a70-4ca3-ad2e-32ea7b8a3606)
![2 1-7](https://github.com/user-attachments/assets/35b78145-c338-4607-9f36-830a49205005)

* After we comment out this line and rerun the logger and grep commands it shows the log with the time