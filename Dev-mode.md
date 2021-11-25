# 4Devs

[TOC] #TODO

## Important

1. **!! Early Alpha-Stage !!**
2. Testing Firmware in Expert-Mode -> Dev-mode is risky
3. All communication Ports are exposed onto/on the host IF EMBA runs in Dev-mode 
4. I recommend a VM or in the very least a private network
5. **!! AFTER changes always run ./dev-tools/check-project.sh !!**

## How-to

1. Install and Setup everything for Django to run:

   ​	`$ sudo ./installer.sh -d`

2. source pipenv:

   ​	`$ pipenv shell`

3. Start the Server:

   ​	`$ ./dev-tools/start-debug-server.sh`

## Network-Architecture

[ TODO put UML like in here]