
## Embark:
---------

This is the name of the webserver that was build with the Django-Framework

### Django:

MTV = model - template - views . The main idea behind django.

Make a model for your data - build a template for how the data is beeing presented to the user - define views for requests 


### Development

Embark is build and hosted from Host while everything else is running in its own separate container.
This provides a minimalistic setup to change anything related to the django-server and the backend.
[More info ](./Dev-mode)


## Emba
-------

Emba provides the main functionalities for the Firmware-analysing process.
It`s run in a docker-container.

[Emba-Wiki](https://github.com/e-m-b-a/emba/wiki)


## Redis
---------

We use a lightweight redis docker image for caching

## MySQL
--------

Embark uses and depends on a MySQL-Database which is also run in a docker-container

## Apache
---------

As the WSGI application we use a standalone Apache-webserver

## Daphne
---------

As the ASGI application we use daphne for our Web-sockets