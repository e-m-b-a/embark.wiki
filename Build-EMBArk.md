## Initial Setup
----------------

1. Clone *EMBArk* github repository i.e `git clone git@github.com:e-m-b-a/embark.git`
2. Change directory to root of the repository i.e `embark`
3. Use `$ sudo ./installer.sh -d `for installing EMBArk

### Updating environment configuration
Refer to `template.env`, you will see the following env variables
```                                                                                                                                                                        1,1           All
DATABASE_NAME: Name of the sql database
DATABASE_USER: User of the database
DATABASE_PASSWORD: For for logging in to the database
DATABASE_HOST: host of the database
DATABASE_PORT: port
MYSQL_PASSWORD: Always equal to DATABASE_PASSWORD for our dev setups
MYSQL_DATABASE: Database that gets created on MySql Container startup. Same as DATABASE_NAME
REDIS_HOST: Host of Redis DB
REDIS_PORT: Port of Redis DB
SECRET_KEY: DJANGO SECRET_KEY
``` 

These Environment-Variables are generated dynamically during install\
but can be set manually by defining your own `.env`file BEFORE installation.\
**!! We DONT recommend doing this !!** \
To generate the django secret key you can use the following python command:\
`python3 -c 'from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())'`

### Building and running containers manualy

1. Build containers

`docker-compose up --no-start`

2. 