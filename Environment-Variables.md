Here’s a list of the environment variables you can provide to your application.

## BIND_IP
`default: 127.0.0.1`

Bind the application server to a specific network interface by IP address, for example: `BIND_IP=192.168.0.2`.

See also: [`PORT`](#PORT).

## PORT
`default: 3000`

Which port the app should listen on, for example: `PORT=3030`

See also: [`BIND_IP`](#BIND-IP).

## MONGO_OPLOG_URL
`default: null`

MongoDB server oplog URL. If you're using a replica set (which you should), construct this url like so: `MONGO_OPLOG_URL="mongodb://user:password@myserver.com:10139/local?replicaSet=(your replica set)&authSource=(your auth source)"`

## MONGO_URL
`default: null`

MongoDB server URL. Give a fully qualified URL (or comma-separated list of URLs) like `MONGO_URL="mongodb://user:password@myserver.com:10139"`. For more information see the [MongoDB docs](https://docs.mongodb.com/manual/reference/connection-string/).

## ROOT_URL
`default: http://localhost:3000`

Provide a full URL to your application like this: `ROOT_URL="https://www.myapp.com"`. 