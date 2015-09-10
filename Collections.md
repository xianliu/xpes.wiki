# Collections
## Set

    let s = new Set()
    s.add("hello").add("goodbye").add("hello")

## Map

    let m = new Map()
    m.set("hello", 42)

## Iterator

    let fibonacci = {
	    [Symbol.iterator]() {
		let pre = 0, cur = 1
		return {
		   next () {
		       [ pre, cur ] = [ cur, pre + cur ]
		       return { done: false, value: cur }
		   }
		}
	    }
	}

	for (let n of fibonacci) {
	    if (n > 1000)
		break
	    console.log(n)
	}

## Destructuring Assignment

    var list = [ 1, 2, 3 ]
    var [ a, , b ] = list
    [ b, a ] = [ a, b ]
