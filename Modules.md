#Modules

The goal for ECMAScript 6 modules was to create a format that both users of CommonJS and of AMD are happy with:

Similar to CommonJS, they have a compact syntax, a preference for single exports and support for cyclic dependencies.
Similar to AMD, they have direct support for asynchronous loading and configurable module loading.
Being built into the language allows ES6 modules to go beyond CommonJS and AMD (details are explained later):

Their syntax is even more compact than CommonJS’s.
Their structure can be statically analyzed (for static checking, optimization, etc.).
Their support for cyclic dependencies is better than CommonJS’s.
The ES6 module standard has two parts:

Declarative syntax (for importing and exporting)
Programmatic loader API: to configure how modules are loaded and to conditionally load modules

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