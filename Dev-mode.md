# 4Devs

[TOC]

## Important

1. **!! Early Alpha-Stage !!**
2. Testing Firmware in Embark-Dev mode is risky (dont emulate firmware)
3. All communication Ports are exposed onto/on the host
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