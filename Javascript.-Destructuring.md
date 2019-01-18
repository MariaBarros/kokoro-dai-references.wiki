"The destructuring assignment syntax is a Javascript espression that makes it possible to extract data from arrays or objects into distinct variables" - Mozilla Developer Network

### Destructuring arrays
```
const myArray = [1,2,3,4,5];
const [x, y, z] = myArray;

console.log(x); // 1 (= console.log(myArray[0]))

const mySecondArray = ["Mary", "Anne", "Carl"];
let name1, name2, name3, name4;
[name1, name2, name3, name4] = mySecondArray;
console. log(name1, name2, name4); // Mary Anne undefined

// Assigning default values
[name1, name2, name3, name4 = "This is the default value"] = mySecondArray;
console. log(name1, name2, name4); // Mary Anne This is the default value

// Ignoring some values
[name1, , name2] = mySecondArray;
console.log(name1, name2) // Mary Carl

// Swapping variables
let a = 100;
let b = 250;
let c = 500;
console.log(a,b,c); // 100 250 500
[b,c] = [c,b];
console.log(a,b,c); // 100 500 250

// Using rest pattern
function sayHi(firstArg, ...restOfArgs){
 console.log(firstArg, restOfArgs);
}

sayHi("Chris", "123 Madison St"); // Chris 123 Madison St
sayHi("Chris", 30, "123 Madison St", 51, false) // Chris [30, "123 Madison St", 51, false]

const colorArray = ["white", "black", "yellow", "blue", "red"];
const [w,b,...restColors];
console.log(w,b,restColors); // white black ["yellow", "blue", "red"]
```

### Destructuring objects

There are two ways for defining a destructured object

```
// The first one
const obj = {"firstName": "Anne", "lastName": "May"};
const {firstName, lastName, order = "100"} = obj; // order not match with a object key but it exists into the object with a default value = 100

console.log(firstName, lastName); // Anne May

// The second one
let firstName, lastName;
({firstName, lastName} = obj);

```
> The object's keys should match with the variables names or attach to the object a key with a default value

#### Using functions
```
// Defining the object in the args
function stateUser({username: "Bob", role}){
	console.log(username);
}

// Setting the variables in the body
function stateUser2(obj){
	const {username: "Bob", role} = obj;
	console.log(username);
}

stateUser({username: "Steve", role: "Invited"}); // Steve
stateUser2({role: "Invited"}); // Bob

function sayIfValid({prop: s}){
	console.log(s);
}

sayIfValid({prop: "It's valid!"}); // "It's valid!"
sayIfValid({propp: "It's valid!"}); // undefined
```
#### Nested objects
```
const nestedObj = {
	title: "My address book",
	entries:[
		{
			name: "Bob",
			number: "12345",
			address: "123 Madison St"
		}
	]
};

const {title, entries} = nestedObj;
console.log(entries); // [object Object] {name: "Bob", number: "12345", address: "123 Madison St"}

// If we want to show the address value of all elements of entries:
for(const {name, address} of entries){
	console.log(`Name: ${name}, address: ${address}`);
}
```

What about if we want to extract a value from de entries object?. For example, we want to show the address value. So, we define:

``
const {title, entries: [{address}]};
``

Now, if we want to show the entries value, the console will show us an error: 'entries is not defined'

``
console.log(entries);
``

But if we want to show the address variable, the console will show us "123 Madison St"

``
console.log(address);
``

Even if we assign new variables

``
const {title, entries: [{name: nnn, address}]};
``

Now "name" is "nnn"

``
console.log(nnn, address) // "Bob" "123 Madison St"
``