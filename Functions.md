# Functions

## Arrow Functions

    odds  = evens.map(v => v + 1)

## Generator Functions


	let fibonacci = {
	    *[Symbol.iterator]() {
	        let pre = 0, cur = 1
	            for (;;) {
	                [ pre, cur ] = [ cur, pre + cur ]
                    yield cur
                }
	    }
	}

	for (let n of fibonacci) {
	    if (n > 1000)
		break
	    console.log(n)
	}
