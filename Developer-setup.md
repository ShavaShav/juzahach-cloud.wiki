**Prerequisites**: Git (see [here](https://www.atlassian.com/git/tutorials/install-git) for help installing)

**Optional**: See ["Gitlab and SSH keys"](https://docs.gitlab.com/ee/ssh/) to set up authenticating to github via SSH instead of username/password.

Use your terminal or [Git Bash](https://gitforwindows.org/)(Windows) for running the commands in the wiki.

See [Git Feature Branch Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow) for a guide on how to make changes and submit them.

## 1. Install NodeJS
* MacOS/Linux: Recommended to use NVM (node version manager). Download and run install script:
```
curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.33.11/install.sh | bash
```
Restart terminal, then install node and set to use LTS version by default:
```
nvm install --lts
nvm use --lts
nvm alias default lts/*
```

* Windows: Download [NodeJS](https://nodejs.org/en/download/) and install.

***

Verify that you have node and npm (node package manager):
```
$ node -v
v8.11.1
$ npm -v
5.6.0
```

## 2. Install MySQL server
* Recommended: Download [XAMPP](https://www.apachefriends.org/download.html) and install MySql module. (Also install Apache for phpMyAdmin control panel)
* Alternatively, you can install [MySQL server](https://dev.mysql.com/downloads/mysql/) on it's own.

## 3. Clone project
```
git clone https://gitlab.cs.uwindsor.ca/juzahach/cloud.git
cd cloud
```

> During the remote git clone, you might receive the following error:
> ```
> fatal: unable to access 'https://gitlab.cs.uwindsor.ca/juzahach/cloud.git/': SSL certificate problem: unable to get local issuer certificate
> ```
> If you are using Windows, you can use Windows Certificate Store (schannel) instead of SSL to authenticate by running the following:
> ```
> git config --global http.sslBackend schannel
> ```
> Another option is to disable ssl altogether (not recommended)
> ```
> git config --global http.sslVerify false
> ```

## 4. Initialize database

Create database for development. Default names and credentials are defined in [config/db.js]

Depending on whether you are using XAMPP or MySQL server directly:

### XAMPP: 
1. Start Apache and MySQL servers. 
2. Go to "Admin" for MySQL to open the control panel.
3. Once in phpMyAdmin, create database `cloud_dev`

### MySQL: 
Create databases:
```
mysql -u root -p -e 'CREATE DATABASE cloud_dev;'
```

## 5. Install dependencies
```
npm install
```

## 6. Migrate database

Create/update tables in development database:
```
./node_modules/sequelize-cli/lib/sequelize db:migrate
```

If you need to undo the last migration:
```
./node_modules/sequelize-cli/lib/sequelize db:migrate:undo
```

## 7. Start development server
```
npm start
```
Use `ctrl-c` to stop. 


To start the user application server on it's own:
```
npm run api
```

To start the edge device server on it's own:
```
npm run edge
```

## 8. Making requests

Use curl or [Postman](https://www.getpostman.com/) to make requests to server:

Example of user registration request:

```
$ curl -H "Content-Type: application/json" \
     -H "Accept: application/json" \
     -X POST \
     -d '{"user":{"username":"test", "email":"test@user.ca", "password":"test"}}' \
     http://localhost:3001/user/register
```