### 1.安装cross-env
    `npm i cross-env --save-dev`
### 2.修改package.json文件
`    "build": "cross-env NODE_ENV=production ENV_CONFIG=prod node build/build.js",
    "build-uat": "cross-env NODE_ENV=uat ENV_CONFIG=prod node build/build.js"
`


