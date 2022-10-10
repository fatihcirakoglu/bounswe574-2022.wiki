# Project Initial Setup
Django framework will be used for this project, django is a high-level Python framework designed for rapid, secure, and scalable web development. Django includes rich support for URL routing, page templates, and working with data.

In this tutorial, a simple Django application will be created with three pages that use a common base template. 

## Prerequisites
- Linux environment will be used for entire development environment. It is suggested to use any distro of linux desktop environments like Ubuntu, Debian etc. Ubuntu mate will be used for this project, so initially create a virtual machine that runs ubuntu mate.
- Install Python latest version on ubuntu
    - If you are using Ubuntu 16.10 or newer, then you can easily install Python 3.6 with the following commands:
        ``` 
        $ sudo apt update
        $ sudo apt install python3.9
        ```
    - If you’re using another version of Ubuntu (e.g. the latest LTS release) or you want to use a more current Python, we recommend using the deadsnakes PPA to install Python 3.9:
        ``` 
        $ sudo apt update
        $ sudo apt install software-properties-common
        $ sudo add-apt-repository ppa:deadsnakes/ppa
        $ sudo apt install python3.9
        ```
- Install git on ubuntu
    - Installation
        ``` 
        $ sudo apt install git
        $ git --version #check version
        ``` 
    - For doing global configuration: 
        ``` 
        $ git config --global user.name "Fatih Cirakoglu"
        $ git config --global user.email "fatih.cirakoglu@boun.edu.tr"
        ```
- Create SSH key
    - Create .ssh folder if it doesnt exist 
        ``` 
        $ mkdir –p $HOME/.ssh
        $ chmod 0700 $HOME/.ssh
        ``` 
    - Generate ssh key
        ``` 
        $ ssh-keygen
        ``` 
    - Display public ssh key
        ``` 
        $ cat ~/.ssh/id_rsa.pub
        ``` 
- Copy your public ssh key to Github via profile settings -> SSH keys page

- Create a repository on Github with a Readme file included with a name eg. bounswe573-2022

- Clone your repository on ubuntu environment with below command.
    ``` 
    $ git clone https://github.com/fatihcirakoglu/bounswe573-2022.wiki.git
    ``` 

## Initialization & Installation 
In this section, a virtual environment will be created in which Django is installed. Using a virtual environment avoids installing Django into a global Python environment and gives you exact control over the libraries used in an application. By using virtual env, requirements.txt file for our project will easily created for our project development environment.
- Go to "bounswe573-2022" folder.
- Create a project folder like "swe_django", in this folder run below commands to create a virtual environment.
    ``` 
    $ sudo apt-get install python3-venv    # If needed
    $ python3 -m venv env
    ``` 
- Activate virtual environment, the environment is activated when the command prompt shows (env) at the beginning.
    ```
    $ pwd
    /home/fatihc/Desktop/bounswe573-2022/swe_django/env/bin/activate

    $ source env/bin/activate  

    (env) fatihc@fatihc-VirtualBox:~/Desktop/bounswe573-2022$
    ```

- Update pip in the virtual environment by running the following command
    ```
    $ python -m pip install --upgrade pip
    ```
- Install Django in the virtual environment by running the following command
    ```
    $ python -m pip install django
    ```

- You now have a self-contained environment ready for writing Django code.

## Create the Django project
 - A Django project can contain multiple apps, each of which typically has an independent function in the project, and the same app can be in multiple Django projects. An app, for its part, is just a Python package that follows certain conventions that Django expects.
- To create a minimal Django app, it's necessary to first create the Django project to serve as the container for the app, then create the app itself. For both purposes, you use the Django administrative utility, django-admin, which is installed when you install the Django package.
- Create "src" folder with the same level of "swe_django" folder in the repository.
- Create django project folder like below.
    ```
    (env) fatihc@fatihc-VirtualBox:~/Desktop/bounswe573-2022$
    $ django-admin startproject  web_project ../src/
    ```
This **startproject** command takes your project folder as an input and creates the following within it:

- **manage.py**: The Django command-line administrative utility for the project. You run administrative commands for the project using 
    ```
    python3 manage.py <command> [options].
    ```

A subfolder named **web_project**, which contains the following files:

- **__init__.py**: an empty file that tells Python that this folder is a Python package.
- **asgi.py**: an entry point for ASGI-compatible web servers to serve your project. You typically leave this file as-is as it provides the hooks for production web servers.
- **settings.py**: contains settings for Django project, which you modify in the course of developing a web app.
- **urls.py**: contains a table of contents for the Django project, which you also modify in the course of development.
- **wsgi.py**: an entry point for WSGI-compatible web servers to serve your project. You typically leave this file as-is as it provides the hooks for production web servers.

### **Create a default database with sqlite**
When you run the server the first time, it creates a default SQLite database in the file **db.sqlite3** that is intended for development purposes, but can be used in production for low-volume web apps. 
If you’re using SQLite, the database will be a file on your computer; in that case, NAME should be the full absolute path in setting.py.

This database file will be removed further and **MySQL** database will be created instead for professional usages for our project.

Create an empty development database by running the following command.
```
$ python manage.py migrate
```
### **Verify that django project is running**
To verify the Django project, make sure your virtual environment is activated, then start Django's development server using the below command. The server runs on the default port **8000**. If you want to use a different port other than the default 8000, specify the port number on the command line, such as **python manage.py runserver 5000**.
```
$ python manage.py runserver

Watching for file changes with StatReloader
Performing system checks...

System check identified no issues (0 silenced).
April 03, 2022 - 15:19:57
Django version 4.0.3, using settings 'web_project.settings'
Starting development server at http://127.0.0.1:8000/
Quit the server with CONTROL-C.
```
Django's built-in web server is intended only for local development purposes. When you deploy to a web host, however, Django uses the host's web server instead. The wsgi.py and asgi.py modules in the Django project take care of hooking into the production servers.

So as a result, we shoul see below window after entering:
http://localhost:8000/

![alt text](https://user-images.githubusercontent.com/33651899/158066190-69186395-8187-4ccc-a3d8-228418bd79c9.jpg)


## Create the Django App
1- Now required django project files are created and server is ready to run our specific application. The application name is **webapp** which will be created.
```
$ pwd
(env) fatihc@fatihc-VirtualBox:~/Desktop/bounswe573-2022/src$
$ python manage.py startapp webapp
```

The command creates a folder called **webapp** that contains a number of code files and one subfolder(**migrations**). From these files, we will frequently work with **views.py** (that contains the functions that define pages in our web app) and **models.py** (that contains classes defining your data objects). The **migrations** folder is used by Django's administrative utility to manage database versions that will be discussed later. There are also the files **apps.py** (app configuration), **admin.py** (for creating an administrative interface), and **tests.py** (for creating tests), which are not covered here.

2 - Modify webapp/views.py to match the following code, which creates a single view for the app's home page
```
from django.http import HttpResponse

def home(request):
    return HttpResponse("Hello, this is initial page of swe573 DJango Project!")
```
3 - Create a file, webapp/urls.py, with the contents below
```
from django.urls import path
from webapp import views

urlpatterns = [
    path("", views.home, name="home"),
]
```
4 - The web_project folder also contains a urls.py file, which is where URL routing is actually handled. Open web_project/urls.py and modify it to match the following code (you can retain the instructive comments if you like). This code pulls in the app's hello/urls.py using django.urls.include, which keeps the app's routes contained within the app. This separation is helpful when a project contains multiple apps.
```
from django.contrib import admin
from django.urls import include, path

urlpatterns = [
    path("", include("webapp.urls")),
    path('admin/', admin.site.urls)
]
```
5 - Run the application 
```
python manage.py runserver
```
![alt text](https://user-images.githubusercontent.com/33651899/158066324-5fda28d8-e977-45ed-9fa0-90f0ea7ff4bf.jpg)


## Use a template to render a page
- The app you've created so far in this tutorial generates only plain text web pages from Python code. Although it's possible to generate HTML directly in code, developers avoid such a practice because it opens the app to cross-site scripting (XSS) attacks. 
- A much better practice is to keep HTML out of your code entirely by using **templates**, so that your code is concerned only with data values and not with rendering. In Django, a template is an HTML file that contains placeholders for values that the code provides at run time. The Django templating engine then takes care of making the substitutions when rendering the page, and provides automatic escaping to prevent XSS attacks
-  Django templates provide flexible options such as template inheritance, which allows you to define a base page with common markup and then build upon that base with page-specific additions.
- In this section, you start by creating a single page using a template. 

1 - In the web_project/settings.py file, locate the INSTALLED_APPS list and add the following entry, which makes sure the project knows about the app so it can handle templating:
```
'webapp',
```
2 - Inside the **webapp** folder, create a folder named templates, and then another subfolder named webapp to match the app name (this two-tiered folder structure is typical Django convention).

3 - In the **templates/webapp** folder, create a file named hello_there.html with the contents below. This template contains two placeholders for data values named "name", and "date", which are delineated by pairs of curly braces, \{{ and }}.
 ```
<!DOCTYPE html>
<html>
    <head>
        <meta charset="utf-8" />
        <title>Hello, Django</title>
        {% load static %}
        <link rel="stylesheet" type="text/css" href="{% static 'webapp/site.css' %}" />
    </head>
    <body>
        <span class="message">Hello, there \{{ name }}!</span> It's \{{ date | date:'l, d F, Y' }} at \{{ date | time:'H:i:s' }}.
    </body>
</html>
```

4 - Also in views.py, modify the hello_there function to use django.shortcuts.render method to load a template and to provide the template context. The context is the set of variables for use within the template. The render function takes the request object, followed by the path to to the template relative to the templates folder, then the context object. 
```
from django.shortcuts import render
import re
from django.utils.timezone import datetime
from django.http import HttpResponse


def home(request):
    return HttpResponse("Hello, this is initial page of Swe573 Django project!")

def hello_there(request, name):
    return render(
        request,
        'webapp/hello_there.html',
        {
            'name': name,
            'date': datetime.now()
        }
    )
```
## Serving Static Files
Static files are pieces of content that your webapp returns as-is for certain requests, such as CSS files. Serving static files requires that the **INSTALLED_APPS** list in settings.py contains django.contrib.staticfiles, which is included by default.
1 - In the project's web_project/urls.py, add the following import statement:
```
from django.contrib.staticfiles.urls import staticfiles_urlpatterns
```
2 - In that same file, add the following line at the end, which includes standard static file URLs to the list that the project recognizes:
```
urlpatterns += staticfiles_urlpatterns()
```
### **Refer to static files in a template**
- In the webapp folder, create a folder named static. Within the static folder, create a subfolder named webapp, matching the app name. The static/hello subfolder ensures that when the app's static files are collected, they're in an app-specific subfolder and won't collide with file from other apps in the same project.
- In the static/webapp folder, create a file named site.css with the following contents. After entering this code, also observe the syntax highlighting that VS Code provides for CSS files, including a color preview.
```
.message {
    font-weight: 600;
    color: blue;
}
```
- In templates/webapp/hello_there.html, add the following lines after the title element. The {% load static %} tag is a custom Django template tag set, which allows you to use {% static %} to refer to a file like the stylesheet.
```
{% load static %}
<link rel="stylesheet" type="text/css" href="{% static 'hello/site.css' %}" />
```
- Also in templates/webapp/hello_there.html, replace the contents body element with the following markup that uses the message style instead of a strong tag:
```
<span class="message">Hello, there \{{ name }}!</span> It's \{{ date | date:'l, d F, Y' }} at \{{ date | time:'H:i:s' }}.
```
- Run the app, navigate to a /webapp/name URL, and observe that the message renders in blue

![alt text](https://user-images.githubusercontent.com/33651899/158069778-295c3ea2-c521-406b-bf9c-218c69265a82.jpg)

## Work with data, data models, and migrations
Many web apps work with information stored in a database, and Django makes it easy to represent the objects in that database using models. In Django, a model is a Python class, derived from django.db.models.Model, that represents a specific database object, typically a table. You place these classes in an app's models.py file.
- With Django, your work with your database almost exclusively through the models you define in code. Django's "migrations" then handle all the details of the underlying database automatically as you evolve the models over time. The general workflow is as follows:
    - Make changes to the models in your ```models.py``` file.
    - Run ```python manage.py makemigrations``` to generate scripts in the migrations folder that migrate the database from its current state to the new state.
    - Run ```python manage.py migrate``` to apply the scripts to the actual database.

The migration scripts effectively record all the incremental changes you make to your data models over time. By applying the migrations, Django updates the database to match your models. Because each incremental change has its own script, Django can automatically migrate any previous version of a database (including a new database) to the current version. As a result, you need concern yourself only with your models in models.py, never with the underlying database schema or the migration scripts. You let Django do that part!

In code, too, you work exclusively with your model classes to store and retrieve data; Django handles the underlying details. In code, too, you work exclusively with your model classes to store and retrieve data; Django handles the underlying details. 

## Types of databases
By default, Django includes a db.sqlite3 file for an app's database that's suitable for development work. As described on when to use SQLite (sqlite.org), SQLite works fine for low to medium traffic sites with fewer than 100 K hits/day, but is not recommended for higher volumes. It's also limited to a single computer, so it cannot be used in any multi-server scenario such as load-balancing and geo-replication.

For these reasons, consider using a production-level data store such as PostgreSQL, MySQL, and SQL Server.

MySQL database will be used in this project.
### **Install MySql Server on Ubuntu**
Run below commands to install MySql on ubuntu
```
$ sudo apt-get update
$ sudo apt-get install mysql-server
```
If MySql server is in another machine, open a port in your server’s firewall (the default port is 3306). It is not needed to do this if the application that uses MySQL is running on the same server.
```
$ sudo ufw enable
$ sudo ufw allow mysql
```
Check your MySql server is running: 
```
$ sudo systemctl status mysql
```
Launch the mysql shell and enter it as the root user:
```
$ sudo /usr/bin/mysql -u root -p
```
Isntall and run MySQL Workbench to monitor and visualize the project's MySql database
```
$ sudo apt install mysql-workbench-community
$ mysql-workbench
```
### **Create MySql Database and Connect it to project**
- Enter MySql database interface
```
$ sudo mysql
```
Show databases, by default, we will have 4 databases already created: **information_schema**, **MySQL**, **performance_schema** and **sys**. We won’t need to touch these, as they contain information important for the MySQL server itself.
```
mysql> SHOW DATABASES;
```
We need to create our project's own MySql database. To create a database in MySQL run the following command, using a meaningful name for your database:
```
#Create Database
mysql> CREATE DATABASE webappdb;

#Create the dbuser
mysql> CREATE USER 'webappdbuser'@'localhost' IDENTIFIED WITH mysql_native_password BY 'swe573.';

#Grant that user has complete access to the database you set up:
mysql> GRANT ALL ON webappdb.* TO 'webappdbuser'@'localhost';
```

You now have a database and user account, each made specifically for Django. Flush the privileges so that the current instance of MySQL knows about the recent changes you’ve made:
```
mysql> FLUSH PRIVILEGES;
```

Rather than specifying your MySQL connection details in the Django configuration file, you can store them in an option file. Many MySQL programs can read option files — also known as configuration files — for information like startup options or connection details.

```
$ cat /etc/mysql/webappdb.cnf
[client]
database = webappdb
user = webappdbuser
password = swe573.
default-character-set = utf8

#Once the file has been edited, you need to restart MySQL for the changes to take effect:
$ sudo systemctl daemon-reload
$ sudo systemctl restart mysql
```

In order to use MySQL with your project, we will need a Python 3 database connector library compatible with Django, so install the MySQL client using the PyPi mysqlclient connector library.
```
#install the necessary MySQL development headers and libraries:
$ sudo apt install libmysqlclient-dev default-libmysqlclient-dev
$ pip install wheel
$ pip install mysqlclient
```
Edit web_project/settings.py like:
```
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.mysql',
        'NAME': 'webappdb',
        'USER': 'webappdbuser',
        'PASSWORD': 'swe573.',
        'HOST': 'localhost',
        'PORT': '3306',
    }
}
```
Next, check for migration changes by running the following:
```
$ python manage.py makemigrations
$ python manage.py migrate
```
Now that our changes have been migrated, you can create an administrative user to use for the Django admin interface. Do this with the createsuperuser command:
```
#You will be prompted for a username, an email address, and a password for your user.
$ python manage.py createsuperuser
```
![alt text](https://user-images.githubusercontent.com/33651899/158075688-21503c88-ad53-40ba-8794-940538e09270.jpg)


## Create requirements file
Now we can create the requirements for our project by running below command. pip freeze lists all the Python packages you have installed in the current environment, including packages you aren't currently using. 
```
pip freeze > requirements.txt
```
Anyone (or any build server) that receives a copy of the project needs only to run the command to reinstall the packages on which the app depends within the active environment.
```
pip install -r requirements.txt
```

Project folder structure is like below after all these instructions:

```
bounswe573-2022
├── README.md
├── requirements.txt
├── src
│   ├── manage.py
│   ├── webapp
│   │   ├── admin.py
│   │   ├── apps.py
│   │   ├── __init__.py
│   │   ├── migrations
│   │   ├── models.py
│   │   ├── __pycache__
│   │   ├── static
│   │   ├── templates
│   │   ├── tests.py
│   │   ├── urls.py
│   │   └── views.py
│   └── web_project
│       ├── asgi.py
│       ├── __init__.py
│       ├── __pycache__
│       ├── settings.py
│       ├── urls.py
│       └── wsgi.py
└── swe_django
    └── env
        ├── bin
        ├── include
        ├── lib
        ├── lib64 -> lib
        ├── pyvenv.cfg
        └── share
```