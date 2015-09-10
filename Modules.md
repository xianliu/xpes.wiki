#Modules

Similar to CommonJS, they have a compact syntax, a preference for single exports and support for cyclic dependencies.
Similar to AMD, they have direct support for asynchronous loading and configurable module loading.
Being built into the language allows ES6 modules to go beyond CommonJS and AMD (details are explained later):


    // --file.js--
    function getJSON(url, callback) {
            let xhr = new XMLHttpRequest();
            xhr.onload = function () { 
            callback(this.responseText) 
        };
        xhr.open("GET", url, true);
        xhr.send();
    }
        
    // --main.js--
    export function getUsefulContents(url, callback) {
        getJSON(url, data => callback(JSON.parse(data)));
    }