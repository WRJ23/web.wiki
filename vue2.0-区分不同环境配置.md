1.安装cross-env
    npm i cross-env --save-dev
2.修改package.json文件
    "build": "cross-env NODE_ENV=production ENV_CONFIG=prod node build/build.js",
    "build-uat": "cross-env NODE_ENV=uat ENV_CONFIG=prod node build/build.js"
3.build/build.js
     process.env.NODE_ENV = 'production'(注释此行)
     修改const spinner = ora('building for production...')改成const spinner = ora('building for ' + process.env.NODE_ENV )
4.build/utils.js
     修改const assetsSubDirectory = process.env.NODE_ENV === 'production'改为const assetsSubDirectory = process.env.ENV_CONFIG === 'prod'
5.


