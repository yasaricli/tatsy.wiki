How to deploy, run your Tatsy app in production.


## Building for production

**(Set NODE_ENV to `production`)**

The **NODE_ENV** environment variable specifies the environment in which an application is running **(usually, development or production)**. One of the simplest things you can do to improve performance is to set **NODE_ENV** to `production.`

    export NODE_ENV=production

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

```JS
# Start 4 worker processes
pm2 start .tatsy/main.js -i 4

# Auto-detect number of available CPUs and start that many worker processes
pm2 start .tatsy/main.js -i max 
```

### Using Forever

Simply install forever globally and forever can be used in a matter of seconds:

    npm install forever -g
    
and run the .tatsy/main.js JavaScript file with forever:

    forever start --spinSleepTime 10000 .tatsy/main.js
    
Where **--spinSleepTime 10000** refers to the minimum uptime (in milliseconds) between launches of a crashing script. This command will work for almost all cases.


