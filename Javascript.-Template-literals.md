We have to embed expressions into string literals because this template makes it easier to create multiline strings and allows string interpolation

The string is enclosed in back-ticks instead of single cuotes or double cuotes.

### Example
```
const firstName = "Sally";
const lastName = "Smith";
const age = 52;

console.log(`Hello ${firstName} ${lastName}. You are ${age} today`);
```
