# EMBARks admin pages

The admin pages allow manipulation of DB data through Djangos default interface.

The initial admin password can be found in the `.env` file and we recommend changing it on production systems!
Defining other staff-member users also is encouraged.


## User administration
Create/update/delete users and other db objects.
There are access Rules that are based on Team-membership - those can be defined here.
![image](https://github.com/user-attachments/assets/b8b5cd12-8be2-4023-b34a-fc3de31c2cf8)

There are access Rules that are based on Team-membership - those can be defined here.

**NOTE: To access the admin pages from outside localhost requires you to define them on startup**
By using the `-b` flag. e.g 
`sudo ./run-server.sh -a 192.168.126.123 -b 192.168.126.1/24`