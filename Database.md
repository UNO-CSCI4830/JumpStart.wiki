If you wish to load MongoDB on your local machine to play around with it, please follow these instructions on how to install MongoDB, the Node.JS drivers, and to add some example documents.

If you have trouble with these instructions, please let me (@djseth-81) know if these instructions don't work, or you can reference the official documentation [here](https://www.mongodb.com/docs/manual/installation/)

# Installing and starting MongoDB

## Windows
1. [Download installer](https://fastdl.mongodb.org/windows/mongodb-windows-x86_64-8.0.3-signed.msi)
2. Follow install prompt
3. Create new DB folder in desired location
4. Open Command Prompt as admin and paste:
  ```"C:\Program Files\MongoDB\Server\8.0\bin\mongod.exe" --dbpath="c:[PATH-TO-DB]```
a. optionally, add to mongod.exe binary to $PATH
5. Open MongoDBCompass app
6. Click the Add New Connection button, or the plus in the Connections column
7. Enter localhost:27017 into URI
8. Select Save & Connect
9. install npm mongodb tools
   `npm install mongodb`

## Mac
1. install packages
```
$ brew tap mongodb/brew
$ brew update
$ brew install mongodb-community@8.0
```
2. launch mongodb
`$ brew services start mongodb-community@8.0`

## RHEL
1. Prep repo
```
$ touch /etc/yum.repos.d/mongodb-org-8.0.repo
$ echo "name=MongoDB Repository" >> /etc/yum.repos.d/mongodb-org-8.0.repo
$ echo "baseurl=https://repo.mongodb.org/yum/redhat/9/mongodb-org/8.0/x86_64/" >> /etc/yum.repos.d/mongodb-org-8.0.repo
$ echo "gpgcheck=1" >> /etc/yum.repos.d/mongodb-org-8.0.repo
$ echo "enabled=1" >> /etc/yum.repos.d/mongodb-org-8.0.repo
$ echo "gpgkey=https://pgp.mongodb.com/server-8.0.asc" >> /etc/yum.repos.d/mongodb-org-8.0.repo
```
2. Install mongodb-org
```
$ sudo yum install mongodb-mongosh-shared-openssl3
$ sudo yum install mongodb-org
```
3. Start mongodb-service
```
$ sudo systemctl start mongod
$ sudo systemctl status mongod
```
    a. Optionally, enable the daemon
    `$ sudo systemctl enable mongod`
4. Launch mongod
`$ mongosh`
5. Installing Node.js MongoDB Drivers
`$ npm install mongodb`

# Building Example Posts DB
Assuming you're in the JumpStart directory, run:
`$ node ./src/backend/loadDB.js`