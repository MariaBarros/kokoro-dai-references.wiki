Javascript inheritance is prototype based. Each object has a private property called the prototype, and the prototype can have a prototype of its own.

Let's see an example:

```
function Animal(name, age, breed){
	this.name = name;
	this.age = age;
	this.breed = breed;
}

Animal.prototype.getBreed = function(){
	console.log(`My breed is ${this.breed}`);
}

const dog2 = new Animal("Boby", 3, "Labrador");
console.log(dog2.getBreed()); // "My breed is Labrador"
```
What about we want to be more specific describing animals. For example, we want to differentiate dogs, cats, etc. So, we can modify Animal constructor and its custom prototype function as follow:

```
function Animal(name, age){
	this.name = name;
	this.age = age;	
}

// We replace getBread function for makeNoise function
Animal.prototype.makeNoise = function(){
	console.log(`generic animal noise`);
}
```

And then, we define Dog that inherits from Animal:

```
function Dog(name, age, breed){
	// Call Animal from Dog context
	Animal.call(this, name, age);	
	this.breed = breed;	
}

const barky = New Dog("Barky", 1, "Labrador");
console.log(barky.name); // "Barky"
```
But if we do this, we´re gonna obtain an error:

```
console.log(barky.makeNoise()); // barky.makeNoise() is not a function
```
That's bacause Dog prototype doesn't have the makeNoise function yeat. It has only the constructor method in its prototype. Check this with:
```
console.log(Dog.prototype);
```
