## install mongo - ubuntu
`sudo apt update` <br>
`sudo apt install mongodb-org`

## terminal login
`mongosh`

## create user with all the roles
`db.createUser({user: "dev",pwd: "kal.ana",roles: [{ role: "enableSharding", db: "happytenant_development" }, { role: "dbAdmin", db: "happytenant_development" }, { role: "dbOwner", db: "happytenant_development" }, { role: "userAdmin", db: "happytenant_development" }, { role: "readWrite", db: "happytenant_development" }, { role: "read", db: "happytenant_development" }]})`

## some useful commands
`show dbs`<br>
`show roles`