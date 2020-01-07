### 1.安装cross-env
    `npm i cross-env --save-dev`
### 2.修改package.json文件
`    "build": "cross-env NODE_ENV=production ENV_CONFIG=prod node build/build.js",
    "build-uat": "cross-env NODE_ENV=uat ENV_CONFIG=prod node build/build.js"
`
### 3.config目录新增uat.env.js文件 uat环境
`'use strict'`
`module.exports = {`
  `NODE_ENV: '"uat"',`
  `// 测试环境调用的API地址`
  `API_ADDRESS: '"https://XXX.com"',`
  `ENV_CONFIG: '"prod"'`
`}`
### 4.修改config/production.env.js 生产环境
`module.exports = {`
  `NODE_ENV: '"production"',`
  `// 生产调用的API地址`
  `API_ADDRESS: '"https://XXX.com"',`
  `ENV_CONFIG: '"prod"'`
`}`
5.修改config/dev.env.js (开发环境配置)
`'use strict'`
`const merge = require('webpack-merge')`
`const prodEnv = require('./prod.env')`
`const prodEnv = require('./uat.env')`
`module.exports = merge(prodEnv, {`
  `NODE_ENV: '"development"',`
  `ENV_CONFIG: '"dev"',`
  `API_ADDRESS: "''"`
  `// ADDRESS: "'http://localhost:8089'",`
`})`
### 3.build/build.js
    ` process.env.NODE_ENV = 'production'(注释此行)`
     `修改const spinner = ora('building for production...')改成const spinner = ora('building for ' + process.env.NODE_ENV )`
### 4.build/utils.js
     `修改const assetsSubDirectory = process.env.NODE_ENV === 'production'改为const assetsSubDirectory = process.env.ENV_CONFIG === 'prod'`
5.

