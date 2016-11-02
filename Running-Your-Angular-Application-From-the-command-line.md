##Running your app

Now we get the real point of all of this, 
after you've written your angular application how do you 
actually run it, to use the services and factory's and whatnot that
you have defined.  

here is a simple example that will display either a default message
if ran with no arguments, otherwise it will display the arguments 
given, but alpha-numerically sorted

`myapp.js`  


    'use strict';
    var cmdLineApp = angular.module('cmd.line.app',[]);

    cmdLineApp.factory("sortString",sortString);
    sortString.$inject = [];
    function sortString(){
        return function(string){
            var parts = string.split(' ');
            return parts.sort().join(' ');
        };
    }
    cmdLineApp.constant('defaultMsg','you must give arguments for me to sort them?');
    cmdLineApp.factory('displayDefaultMsg',displayDefaultMsg);
    displayDefaultMsg.$inject = ['defaultMsg'];
    function displayDefaultMsg(defaultMsg){
        return function(){
            return defaultMsg;
        };
    }
    cmdLineApp.factory('getCommandLineArgs',getCommandLineArgs);
    getCommandLineArgs.$inject = [];
    function getCommandLineArgs(){  
        return function(){
            process.argv.shift();
            process.argv.shift();
            return process.argv.length && process.argv.join(' ') || '';
         }
    }
    cmdLineApp.run(runFunc);
    runFunc.$inject = ['getCommandLineArgs','displayDefaultMsg','sortString'];
    function runFunc(getCommandLineArgs,displayDefaultMsg,sortString){
        var cmdLineString = getCommandLineArgs(),
            rtnString;
        if(cmdLineString !== ''){
            rtnString = sortString(cmdLineString);
        }else{
            rtnString = displayDefaultMsg();
        }
        console.log(rtnString);
    }
    module.exports = cmdLineApp.name;

then you can make a file to load the app: 

`load.js`  

    'use strict';

    var use_angular = require('node-ng');
    var angular_func = function(){
        var app = angular.module(require('./myapp.js'));
        ng_bootstrap(app);
    };
    use_angular(angular_func);


now to run the app, you just treat load.js like any node module and run like this:
`node load.js` which would display the default message, or `node load.js 2 4 3 1 6 7 5 9 8`
to print `1 2 3 4 5 6 7 8 9` to the screen 