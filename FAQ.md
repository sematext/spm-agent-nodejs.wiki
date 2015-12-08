# Setup Questions 

## What Windows Users need to know to install spm-agent-nodejs
Please check [node-gyp install instructions](https://github.com/nodejs/node-gyp#installation) and install the c++ compiler first. 

## How to configure spm-agent-nodejs for my app using PM2 process manager

If you use PM2 to start your node.js process, then use in your [pm2 application config file](http://pm2.keymetrics.io/docs/usage/application-declaration/#application-declaration-file) following environment section: 
```js
{ 
   "env": { 
      "SPM_TOKEN": "YOUR_SPM_TOKEN",
      "spmagent_dbDir": "./spmdb",
      "spmagent_logger__dir": "./spmlogs",
      "spmagent_logger__silent" = false,
      "spmagent_logger__level": "error"
}
```
