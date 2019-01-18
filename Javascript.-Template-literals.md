We have to embed expressions into string literals because this template makes it easier to create multiline strings and allows string interpolation

The string is enclosed in back-ticks instead of single cuotes or double cuotes.

### Examples
```
const firstName = "Sally";
const lastName = "Smith";
const age = 52;

console.log(`Hello ${firstName} ${lastName}. You are ${age} today`);

const isTrue = true;
console.log(`Is true?: ${!isTrue}`);

const dateNow = new Date();
console.log(`Today is: ${dateNow.toLocaleString()}`);
```
#### Template literals into template literals
```
const myArray = [1,2,3,4,5];
console.log(`${myArray.map(num => `Your result is: ${num + 5}` )}`);

const pizzaToppings = ["peperoni", "cheese", "sauce"];
const myPizzaArticle = (
	`<article>
		<h1>Pizza Ingredients</h1>
		<ul>
  		${pizzaToppings.map( (ingredient) => `<li>${ingredient}</li>`).join("\n")}
		</ul>
	</article>`);

console.log(myPizzaArticle);
```