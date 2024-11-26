If you wish to load MongoDB on your local machine to play around with it, please follow these instructions on how to install MongoDB, the Node.JS drivers, and to add some example documents.

If you have trouble with these instructions, please let me (@djseth-81) know if these instructions don't work, or you can reference the official documentation [here](https://www.mongodb.com/docs/manual/installation/)

# Installing and starting MongoDB

## Windows
1. [Download installer](https://fastdl.mongodb.org/windows/mongodb-windows-x86_64-8.0.3-signed.msi)
2. Follow install prompt
3. Create new DB folder in desired location
4. Open Command Prompt as admin and paste into the window:
  ```"C:\Program Files\MongoDB\Server\8.0\bin\mongod.exe" --dbpath="c:[PATH-TO-DB]```
5. Open MongoDBCompass app
6. Click the Add New Connection button, or the plus in the Connections column
7. Enter localhost:27017 into URI
8. Select Save & Connect
9. install npm mongodb tools by copying the below line into Command prompt or Powershell
   ```npm install mongodb```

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
2. Install mongodb-org packages
```
$ sudo yum install mongodb-mongosh-shared-openssl3
$ sudo yum install mongodb-org
```
3. Start mongodb-service
```
$ sudo systemctl start mongod
$ sudo systemctl status mongod
```
4. To launch mongod shell:
```$ mongosh```
5. Install Node.js MongoDB Drivers
```$ npm install mongodb```

# Building Example Posts DB
Assuming you're in the JumpStart directory, run:
```$ node ./src/backend/loadDB.js```

# Interfacing DB with React
It's likely your cache might cause problems when loading this database. Here's how we can fix this:
0. Stop all node and npm stuff by running the following commands
```
killall node
killall node
```
1. In your package.json file, add the following field:
```"proxy": "http://localhost:3001"```
2. Delete package-lock.json
3. delete the node_modules folder
4. Re-install node_modules by running
```npm install```

After you perform the above steps, you will need to run (assuming you're in the JumpStart directory) ```node src/backend/server.js``` in order for React to pull from the DB.