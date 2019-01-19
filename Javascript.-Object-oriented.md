With OOP (Object Oriented Programming) the basic idea is to use objects to represent real world things. Objects have own properties and functions (methods), and can contain data and other code to represent info about you're trying to model.

Data and methods inside the object are encapsulated.

Javascript is dynamic and does not provide a traditional class implementation per se. In Javascript we can define a "class" defining a function. For example:

```
function Ship(){
  this.floats = true;
  this.material = "steel";
  this.whatAmI = function(){
    console.log(this.material);
  }
}
```
Now, if we want to use this functions we'll create an object instance

```
const myShip = new Ship();
myShip.whatAmI();
```
> When the instance is created, all the properties and methods are copied(!!!) over to the instance.