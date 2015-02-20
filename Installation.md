#A4AI REST API
## Installation

###Mongo db
MongoDB is needed to host all data. To install it type the following commands (from [Install MongoDB on Ubuntu](http://docs.mongodb.org/manual/tutorial/install-mongodb-on-ubuntu/)):
```sh
$ sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 7F0CEB10
$ echo 'deb http://downloads-distro.mongodb.org/repo/ubuntu-upstart dist 10gen' | sudo tee /etc/apt/sources.list.d/mongodb.list
$ sudo apt-get update
$ sudo apt-get install -y mongodb-org
```
###Python
Python 2.7 interpreter is needed to execute the code. Normally it comes with Linux distributions, in case you need to install it:
```sh
$ sudo apt-get install python
```
###Pip
Pip is the dependency manager for Python, we need it to install all dependencies:
```sh
$ sudo apt-get install python-pip
```
###Apache
Normally it is installed if you selected the LAMP option, if not:
```sh
$ sudo apt-get install apache2
```
###mod_wsgi
It is needed to run Python Flask code from Apache:
```
$ sudo apt-get install libapache2-mod-wsgi
```
###Git
We will need it for the next step
```sh
$ sudo apt-get install git
```

###Get the code from Github
The best way to download all for the project is to clone from Github, we need the [a4aiAPI project](https://github.com/weso/a4aiAPI) and the [a4aiDom project](https://github.com/weso/a4aiDom).
```sh
$ mkdir api && cd api # (optional) to keep things in order
$ git clone https://github.com/weso/a4aiAPI.git
$ git clone https://github.com/weso/a4aiDom.git
```

##Dependencies
There are two major things to take into account:
* VirtualEnv (optional but advised): It creates an unique enviroment for an app, without version dependencies collisions
* requirement.txt: Both projects have this file, that contains all the dependencies required by the project.

```sh
$ pip install virtualenv
$ virtualenv apienv
$ source apienv/bin/activate
$ pip install -r a4aiAPI/requirements.txt
$ pip install -r a4aiDom/requirements.txt
$ deactivate
```

##Configuration
###WSGI
We will deploy the API written in Python through Apache, for that purpouse we need to use mod_wsgi, previously installed.

First of all we need to create the api.wsgi file with the following code
```python
import sys
sys.path.insert(0, '/path/to/api_project')

activate_this = '/path/to/your_virutalenv/bin/activate_this.py'
execfile(activate_this, dict(__file__=activate_this))

from api.api import app as application
```
Now we are going to edit the virtual host to tell Apache how to deploy the API
```sh
$ sudo vim /etc/apache2/sites-enabled/000-default.conf
```
and we add the next code
```apache
 #API configuration
 WSGIScriptAlias /path_for_requests /path/to/wsgi_file
 WSGIDaemonProcess api processes=1 threads=5
 WSGIProcessGroup api
 
 <Directory /path/to/api_folder>
        <Files api.wsgi>
            Require all granted
        </Files>
</Directory>
```
Now we can restart Apache and access to the API at http://yourdomain_or_ip/api
```sh
$ sudo service apache2 restart
```

###Data
To import all data to MongoDB you must run 
```sh
$ cd a4aiAPI/initial_data
$ sh update_initial_data.sh

```

Now you can enjoy the API with all data