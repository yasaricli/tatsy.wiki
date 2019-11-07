How to deploy, run your Tatsy app in production.


## Building for production

**(Set NODE_ENV to `production`)**

The **NODE_ENV** environment variable specifies the environment in which an application is running **(usually, development or production)**. One of the simplest things you can do to improve performance is to set **NODE_ENV** to `production.`


export **environments** [All Environment Variables](https://github.com/tsepeti/tatsy/wiki/Environment-Variables)

    cd your_app_directory

    export NODE_ENV=production
    export MONGO_URL=mongodb://127.0.0.1:27017/test
    export ROOT_URL=https://api.example.com
  
and build generate **.tatsy/.main.js**

    yarn build

## Using Process Manager

For production, you should not simply use `node .tatsy/main.js` — if your app crashes, it will be offline until you restart it.

The most popular process managers for Node are:

* [PM2](https://github.com/Unitech/pm2)
* [Forever](https://github.com/foreversd/forever)

### Using PM2

Simply install pm2 globally and forever can be used in a matter of seconds:

    npm install pm2 -g

For pm2 you can use cluster directly through a command. For example,

config.json
```JS
{
  "name" : "api",
  "script" : "main.js",
  "cwd" : "./tatsy",
  "env": {
    "NODE_ENV": "production",
    "MONGO_URL": "mongodb://127.0.0.1:27017/test",
    "ROOT_URL": "https://api.example.com",
  }
}
```

Once edited at your convenience you can **[start|restart|stop|delete]** this file via CLI:
    
    pm2 start config.json

### Using Forever

Simply install forever globally and forever can be used in a matter of seconds:

    npm install forever -g
    
and run the .tatsy/main.js JavaScript file with forever:

    forever start --spinSleepTime 10000 .tatsy/main.js
    
Where **--spinSleepTime 10000** refers to the minimum uptime (in milliseconds) between launches of a crashing script. This command will work for almost all cases.