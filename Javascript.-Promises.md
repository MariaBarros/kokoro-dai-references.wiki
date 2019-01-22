>A promise is a proxy for a value not necessarily known when the promise is created - Mozilla Developer Network

Promises (similar to callbacks) are used for async computations. Think of a promise as representating as a value that may be available now, later or never. Through promises we can associate a handler with a async action.

A promise exists in three states:
* Pending: initial state, not fulfilled
* Fulfilled: OK! Got it
* Rejected: failed

Promise constructor has two callback functions as parameterss: one for the fulfilled Promise state, and the other for the rejected Promise state.

Let's see an example:
```
// Creating a Promise object
const testPromise = new Promise((resolve, reject)=>{
	resolve("promise OK!");
});

// Using the instance of the promise
testPromise.then((resolveMessage)=>{	
	console.log(resolveMessage);
	console.log("This is running after the promise is resolve");
});
```

Another way for doing this is:
```
testPromise
	.then(resolveMessage => console.log(resolveMessage))
	.then(()=> console.log("This is running after the promise is resolve"))
	.catch((err)=> console.log(`Error: ${err}`));

// or:
Promise.resolve("Promise OK!")
		.then(
			msg => console.log(msg),
			err => console.log(err)
		).catch((err)=> console.log(data));		
```

Or we can change the promise state inner
```
Promise.resolve("Promise OK!")
		.then(
			res => return Promise.reject(),
			err => console.log(err)
		)
		.then(
			res => console.log("OK!"),
			err => console.log("Inner promise rejected")
		)
		.catch((err)=> console.log(data));		
```

Let's see another example:
```
function timeLogger(msg, time){
	return new Promise( (resolve, reject) =>{
		setTimeout(()=>{
			resolve(msg);
		},time);

		if(typeof msg !== "string" || typeof time !== "number")
			reject();
	});
}

timeLogger("first", "100")
	.then(message => console.log(message))
	.catch(err => console.log("incorrect input") ;)

timeLogger("first",100)
	.then(message => {
		console.log(message);
		return timeLogger("second", 200);
	})
	.then((data)=>console.log(data))
	.catch(err => console.log("incorrect input") ;)
```
If we have a group of promises, we can call all together:
```
const prom1 = Promise.resolve("A");
const prom2 = Promise.resolve("B");
const prom3 = Promise.resolve("C");
const prom4 = Promise.reject("rejected");

Promise.all([prom1, prom2, prom3])
	.then(data => console.log(data)); // ["A", "B", "C"]

//If one of them is rejected, the promise is rejected
Promise.all([prom1, prom2, prom4])
	.then(data => console.log(data))
	.catch(err => console.log(err)); // "rejected"
```

The following example get a userName and its max purchase
```
const userName = new Promise((resolve, reject) =>{
	setTimeout(()=>{
		resolve({res: "Luke"});
	},1000);
});

const maxPurchase = new Promise((resolve, reject) =>{
	setTimeout(()=>{
		resolve({res: 1000});
	},500);
})

Promise.all([username, maxPurchase])
	.then(data=>{
		data.map(entry=>entry.res)
	})
	.then(content => console.log(content))
	.catch(err=>console.log(err));
```
The Promise.race() method returns a promise that resolves or rejects as soon as one of the promises in an iterable resolves or rejects, with the value or reason from that promise.
```
Promise.race([username, maxPurchase])
	.then(data=>{
		// Both resolve but maxPurchace is faster
		data.map(entry=>entry.res)
	})
	.then(content => console.log(content))
	.catch(err=>console.log(err));
```