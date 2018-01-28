# Installation Notes
![XKCD tells how it really is](https://imgs.xkcd.com/comics/universal_install_script.png)

Better installation instructions can be found on our confluence documentation - https://nearbeach.atlassian.net/wiki/spaces/HTI/overview

The following instructions were created on Ubuntu Server 16.04.02 LTS (https://www.ubuntu.com/download/server) in a virtual machine. However slight modification of the instructions and you will be able to install it on most devices.

## Required Software for Testing
* Python 2 or 3
* Django
* Pillow

## Required Software for Production
* Python 2 or 3
* Django
* Pillow
* Apache2 or variant

Please note - I have not tested NearBeach with other webserver software

# Install Python
Please install python from the following website - https://www.python.org/downloads/

# Install Django
Please follow the instructions from the following website - https://docs.djangoproject.com/en/1.10/topics/install/

# Install Django Modules

Django will require you to install the following. First you will need to install some libraries.

Debian/Ubuntu
    
    sudo apt-get install python-imaging python-dev libjpeg8-dev libapache2-mod-wsgi virtualenv libmysqlclient-dev

Django Libraries to install

    sudo pip install Django==1.11 simplejson pillow mysqlclient

# Install Apache2
If you are only testing NearBeach to see if it meets your requirements, the Django web framework has a testing server built into it. You can easily use this to test NearBeach without having to install Apache2.

## Linux
### Ubuntu
https://help.ubuntu.com/lts/serverguide/httpd.html
### Debian
https://wiki.debian.org/Apache


# Install NearBeach
The following instructions are assuming that you are setting up NearBeach from scratch. If you have already setup the current module or have setup an equivalent, then you may skip that module.  The steps are in modules and each module can be skipped if an alternative solution has already been presented.

## Create Django Project
Navigate to an appropriate folder to store web documents. Use the following command to create a Django project

    django-admin startproject <<project name>>

Please note - the project name will NOT be called "NearBeach".

## Download NearBeach into Django Project

    cd ./<<project name>>
    git clone https://github.com/robotichead/NearBeach

As the project is currently in ALPHA stage, the project has not been hosted on pip. This will occur during the final stages of the beta where we start implementing the correct version numbering.

## Edit the project's settings.py to include NearBeach

    nano ./<<project name>>/settings.py

Add the following line to the "INSTALLED_APPS" section

    'NearBeach.apps.NearBeachConfig',

Now save the document

### Enabling reCAPTCHA (optional)

Register an account at [Google reCAPTCHA](https://www.google.com/recaptcha/intro/invisible.html).

    nano ./<<project name>>/settings.py

The following variables will need to be placed into your settings.py. 

    RECAPTCHA_PUBLIC_KEY = 'Your public key'
    RECAPTCHA_PRIVATE_KEY = 'Your private key'

Please note - this is a temporary solution.


## Security
Add the following lines of code into the settings.py

    SECURE_SSL_REDIRECT = True
    SESSION_COOKIE_SECURE = True
    CSRF_COOKIE_SECURE = True
    CSRF_HTTPONLY = True

## Email

    nano ./<<project name>>/settings.py

Add the following lines of code into the settings.py

    EMAIL_BACKEND = 'django.core.mail.backends.smtp.EmailBackend'
    EMAIL_USE_TLS = True
    EMAIL_HOST = '<< your email host >>'
    EMAIL_PORT = 25
    EMAIL_HOST_USER = '<< your username >>'
    EMAIL_HOST_PASSWORD = '<< your password >>'
    DEFAULT_FROM_EMAIL = EMAIL_HOST_USER


## Private Documents

    nano ./<<project name>>/settings.py

Add the following lines of code into the settings.py

    PRIVATE_MEDIA_URL = '/private/' #Can change
    if DEBUG:
        # dev
        import os
    
        PROJECT_PATH = os.path.abspath(os.path.dirname(__file__))
        PRIVATE_MEDIA_ROOT = os.path.join(PROJECT_PATH, 'private')
        PRIVATE_MEDIA_SERVER = 'DefaultServer'
    else:
        # prod
        PRIVATE_MEDIA_ROOT = '<< private documents location >>'
        PRIVATE_MEDIA_SERVER = 'ApacheXSendfileServer'

The following redundant code will need to be used at the moment.

    STATIC_URL = '/static/'
    STATIC_ROOT= os.path.join(BASE_DIR,'static/')
    MEDIA_URL = '/media/'
    MEDIA_ROOT = os.path.join(BASE_DIR,'media/')



## Edit the project's URL.py to include NearBeach

    nano ./<<project name>>/url.py

Either of the following can be entered into the "urlpatterns" section

    url(r'^', include('NearBeach.urls')),
    url(r'NearBeach/^', include('NearBeach.urls')),

Please make sure that the following import is included at the top of the file

    from django.conf.urls import include



## Create Database/Migrations
The database will need to be setup. Please note by default Django uses sqlite3, however it is possible to setup NearBeach to use a mysql database.

    python ./manage.py migrate
    python ./manage.py migrate NearBeach

## Create superuser
A superuser will need to be created. This superuser will be able to enter the ADMIN site of Django, which from there will be able to do administration items.

    python ./manage.py createsuperuser

Enter in the correct details for the superuser

## Collect the static

The website uses static images, javascript, and CSS. You will need to collect this data to the static folder (set in the settings.py). Please run the following command

    python ./manage.py collectstatic

## SQLITE3 - allow apache2 access to edit.


## Test Server
Run the following command to test the server.

    python ./manage.py runserver

If you do not see any errors then the basic installation has been complete. You will now be able to test the server. However this is not ready for production. localhost:8000/NearBeach or localhost:8000/ depending which line you included in your URL file.


## Create the default groups in NearBeach
After a super user has been created, go to the administration section and choose "Group"



## Allowing Apache2 to access static and media files

The following will need to be added to your apache configuration files (/etc/apache2/sites-enabled/)

    Alias /static/ /{location to project}/static
    <Directory {location to project}/static/>
        Require all granted
    </Directory>

    Alias /media/ /{location to project}/media/
    <Directory {location to project}/media/}
        Require all granted
    </Directory>

## Deploying Website