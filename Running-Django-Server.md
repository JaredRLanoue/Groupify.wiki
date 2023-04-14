# Setup Django Server

This guide will walk you through how to set up the Django server for our application.
This guide uses Windows command prompt.

## 1. Setup the PostgreSQL Database

First you will want to set up the database for our application. To do this follow the instructions given in the wiki [here](https://github.com/JaredRLanoue/Groupify/wiki/Docker-PostgreSQL-Database-Setup).

## 2. Clone the Groupify Repository

Start off by opening the command prompt and navigating to the directory you wish to place repository and clone it to that location using:

```
git clone https://github.com/JaredRLanoue/Groupify.git
```

Once the repository is cloned navigate to the `Groupify\Groupify-Project` directory.

## 3. Creating and Activating the Virtual Environment  

Next we need to create a virtual environment to work in. We can do this by using the command:

```
py -m venv <virtual environment name>
```

For the sake of this wiki, the virtual environment name, `GroupifyVE` will be used.

To activate the virtual environment, we need to use the command: 

```
GroupifyVE\Scripts\activate.bat
```

## 4. Installing Django and Requirements

For the next step, we will install django using the command:

```
pip install django
```

Once that has completed, we can install the requirements using the command:

```
pip install -r requirements.txt
```

Finally we can check if everything is installed correctly by entering `django-admin --version`. If installed correctly the current version of Django should be outputted.

## 5. Starting the Server

Once Django is installed, we can enter the command:

```
py manage.py runserver
```

This will start running the Django server for our project.

We can access our main page on the server by then finally going to your browser and entering `http://localhost:8000`.





