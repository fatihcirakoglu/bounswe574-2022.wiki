
## Debugging Application in Local Environment:

1. Clone repository from git@github.com:fatihcirakoglu/bounswe573-2022.git
2. Install and create a MySQL database with credendials below.
```
$sudo apt-get install mysql-server
```
3. Install MySQL workbench: mysql-workbench
https://dev.to/gsudarshan/how-to-install-mysql-and-workbench-on-ubuntu-20-04-localhost-5828

4. Open MySQL workbench: mysql-workbench and create a DB with name "webappdb". 
Run this command: Go to mysql commandline and run: 
```
CREATE USER 'webappdbuser'@'localhost' IDENTIFIED WITH mysql_native_password BY 'swe573.';
```
DB_NAME=webappdb
DB_USER=webappdbuser
DB_PASSWORD=swe573.

5. Go to main project folder where docker compose files reside
Then run: 
```
$ docker-compose -f docker-compose.yml up
```
6. Go to any explorer and view: http://localhost

## Deployment
Viewing Application In AWS machine: By using secret key that is provided during creation of machine instance, you can login with below credentials to AWS E2C machine.
```
$ ssh -i djangokey.pem ec2-user@52.87.173.228
```
- You will be connected to AWS E2C mahine terminal, just go to $ cd /home/ec2-user/production/bounswe573-2022 
- Then run: $ docker-compose -f docker-compose-production.yml up

- Finally project will run and you can view project page with below link: URI of Project: http://ec2-52-87-173-228.compute-1.amazonaws.com/