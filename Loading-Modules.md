To load external modules to use inside your app, just require the npm module (as long as youve installed it with npm)
ie:

    npm install angular-node-fs


then in your code  

    require('angular-node-fs');
    var nodeFsApp = angular.module('node.fs.app'); // no require list so give defined module
    var myApp = angular.module('app',[nodeFsApp.name]); // add node.fs.app to our app as a requirement