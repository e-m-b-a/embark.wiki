# Overview

[TOC]

## Embark:
---------

This is the Docker-Container name and webserver that was build with Django

### Django:

MTV = model - template - views . The main idea behind django.

Make a model for your data - build a template for how the data is beeing presented to the user - define views for requests 


### Development

Embark is build and hosted from Host while everything else is running in its own seperate docker container
[More info ](./Dev-mode)


## Emba
-------

Emba provides the main functionalities for the Firmware-analysing process.
It`s run [TODO] in a docker-container or directly inside the Embark-container.

[Emba-Wiki](https://github.com/e-m-b-a/emba/wiki)


## Redis
---------
[TODO]

## MySQL
--------

Embark uses and depends on a MySQL-Database which is also run in a docker-container