### 1.安装cross-env

     npm i cross-env --save-dev

### 2.修改package.json文件

     "build": "cross-env NODE_ENV=production ENV_CONFIG=prod node build/build.js",
     "build-uat": "cross-env NODE_ENV=uat ENV_CONFIG=prod node build/build.js"

### 3.config目录新增uat.env.js文件 uat环境

     'use strict'
     module.exports = {
       NODE_ENV: '"uat"',
       // uat调用的API地址
       API_ADDRESS: '"https://xxx.com"',
       ENV_CONFIG: '"prod"'
     }

### 4.修改config/production.env.js 生产环境

     module.exports = {
      NODE_ENV: '"production"',
      // 生产调用的API地址
      API_ADDRESS: '"https://XXX.com"',
      ENV_CONFIG: '"prod"'
     }

### 5.修改config/dev.env.js 开发环境

     'use strict'
     const merge = require('webpack-merge')
     const prodEnv = require('./prod.env')
     const prodEnv = require('./uat.env')

     module.exports = merge(prodEnv, {
       NODE_ENV: '"development"',
       ENV_CONFIG: '"dev"',
       API_ADDRESS: "''"
       // ADDRESS: "'http://localhost:8089'",
     })

### 6.build/build.js

     找到process.env.NODE_ENV = 'production'注释掉
     找到const spinner = ora('building for production...')
     改成const spinner = ora('building for ' + process.env.NODE_ENV )
    
### 7.build/utils.js

     找到const assetsSubDirectory = process.env.NODE_ENV === 'production'
     改成const assetsSubDirectory = process.env.ENV_CONFIG === 'prod'

### 8.build/webpack.base.conf.js 修改如下部分代码

       output: {
         path: config.build.assetsRoot,
         filename: '[name].js',
         publicPath: process.env.NODE_ENV === 'production'
         publicPath: process.env.ENV_CONFIG === 'prod'  //此行
           ? config.build.assetsPublicPath
           : config.dev.assetsPublicPath
       },

### 9.build/webpack.prod.conf.js 修改如下

     const env = process.env.NODE_ENV === 'testing'
       ? require('../config/test.env')
       : require('../config/prod.env')
     改成
     const env = require('../config/'+process.env.NODE_ENV+'.env')

### 10.区分环境判断

     switch (process.env.NODE_ENV) {
      case 'development':
      break
      case 'uat':
      break
      case 'production':
      break
     }