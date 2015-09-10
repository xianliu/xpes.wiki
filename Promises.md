# Promises

A Promise represents a proxy for a value not necessarily known when the promise is created. It allows you to associate handlers to an asynchronous action's eventual success value or failure reason. This lets asynchronous methods return values like synchronous methods: instead of the final value, the asynchronous method returns a promise of having a value at some point in the future.

    'use strict';
	var promiseCount = 0;

	function testPromise() {
	    var thisPromiseCount = ++promiseCount;

	    var log = document.getElementById('log');
	    log.insertAdjacentHTML('beforeend', thisPromiseCount +
		') Started (<small>Sync code started</small>)<br/>');

	    // We make a new promise: we promise the string 'result' (after waiting 3s)
	    var p1 = new Promise(
		// The resolver function is called with the ability to resolve or
		// reject the promise
		function(resolve, reject) {
		    log.insertAdjacentHTML('beforeend', thisPromiseCount +
		        ') Promise started (<small>Async code started</small>)<br/>');
		    // This only is an example to create asynchronism
		    window.setTimeout(
		        function() {
		            // We fulfill the promise !
		            resolve(thisPromiseCount);
		        }, Math.random() * 2000 + 1000);
		});

	    // We define what to do when the promise is fulfilled
	    // but we only call this if the promise is resolved/fulfilled
	    p1.then(
		// Just log the message and a value
		function(val) {
		    log.insertAdjacentHTML('beforeend', val +
		        ') Promise fulfilled (<small>Async code terminated</small>)<br/>');
		})
	    .catch(
		// Rejected promises are passed on by Promise.prototype.then(onFulfilled)
		function(reason) {
		    console.log('Handle rejected promise ('+reason+') here.');
		});

	    log.insertAdjacentHTML('beforeend', thisPromiseCount +
		') Promise made (<small>Sync code terminated</small>)<br/>');
	}