# 4Devs

## Important

1. **!! Early Alpha-Stage !!**
2. Testing Firmware in Expert-Mode -> Dev-mode is risky
3. All communication Ports are exposed onto/on the host IF EMBA runs in Dev-mode 
4. I recommend a VM or in the very least a private network
5. **!! AFTER changes always run ./dev-tools/check-project.sh !!**
6. Currently we run the Django-Server on the host without docker, since thats the easiest way to fully support EMBA.
<!---(BUT feel free to try the fully dockerized verison.(`$sudo ./installer.sh -D`)-->


## How-to

1. Install and Setup everything for Django to run:

   ​	`$ sudo ./installer.sh -F`

2. source pipenv:

   ​	`$ pipenv shell`

3. Start the Server:

   ​	`$./embark/manage.py runserver <port>` \
   *(For full functionality use the `$ sudo ./dev-tools/debug-server-start.sh`)*

## Network-Architecture
<!--- TODO add UML-like --->