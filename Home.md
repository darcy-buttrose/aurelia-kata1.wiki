# Welcome to the aurelia-kata1 wiki!

## Install
1. use github tools to download this repo into a new directory
1. open node command shell in new directory
1. execute `npm install babel -g`
1. execute `npm install jspm -g`
1. execute `npm install`
1. execute `jspm install -y`

## Jasmine JSPM Node Adjustment
1. edit "jspm_packages\npm\jasmine-core@2.3.3\lib\jasmine-core.js"
1. insert the following code at line 6 before the declaration of rootPath.
1. `__dirname =  __dirname.replace(/^v\//,'C:/dev/');`

## Running Tests
1. execute `jspm run testRunner`

## Running Express Server
1. execute `babel-node server.js`
1. browse to `http://localhost:3000`