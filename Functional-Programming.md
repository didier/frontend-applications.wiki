# What is "functional programming"?

Functional programming is a programming style centered around, well, functions. Essentially, a functional pattern should only take a value and return a value, without modifying — or _mutating_ — the initial value.

Say, I have a person object with the following data:

```js
const person = {
  firstName: 'John',
  lastName: 'Doe',
};
```

If I want to greet the person once they log in, I'd write a function like this.

```js
const greetPerson = (person) => {
  return `Hello ${person.firstName} ${person.lastName}!`;
};
```

This is a rather sandboxed example, but this methodology applies to bigger functions as well.

If I were to have an array of numbers, say `[2, 4, 6, 8]` and I want to write a function that returns quadratics of these numbers. I would use the JavaScript `Array.prototype.map()` function to do so, and inside it run the function that raises the values to the power of two.

```js
const numbers = [2, 4, 6, 8];

const quadratics = numbers.map((number) => {
  return number * number;
});
```

We could make this more simple by directly retuning the quadratic number, like so:

```js
const powers = numbers.map((number) => number * number);
```

However, there's a better way. As mentioned before, the point of functional programming is to write single-job utility functions to transform data.

```js
const numbers = [2, 4, 6, 8];

const powerOfTwo = (number) => number * number;

// The function automatically gets passed all the arguments of the `.map()`
const quadratics = numbers.map(powerOfTwo); // [4, 8, 16, 32]
```

Taking this one step further, we could make the a version of the `powerOfTwo` that accepts an array, transforms it and yields it back.

```js
const powerOfTwo = (number) => number * number;

function arrayToPowerOfTwo(array) {
  return array.map(powerOfTwo);
}

arrayToPowerOfTwo(numbers); // [4, 8, 16, 32]
```

## Pure Functions

This `powerOfTwo` function is what's called a "Pure Function". A pure function is a function that returns exactly the same format of data as it receives. `powerOfTwo` takes a number and yields a number. If called without parameters, a pure function should not do anything. And it should not produce any side effects — meaning it should do anything else than transform and return the passed data. The `greetPerson` function above is _not_ a pure function, because it takes an object and returns a string.

## Applying these concepts

In my project, I have a folder with utility scripts. One of these utilities is `replaceAll`. This is essentially a polyfill for `String.prototype.replaceAll`, [coming in ES2021](https://dev.to/albertomontalesi/everything-new-coming-in-es2021-2l5l). This function takes a string, the part to replace, and what to replace it with and returns a new string with the replaced parts. It looks like this.

```js
export function replaceAll(string, replace, replaceBy) {
  const regex = new RegExp(replace, 'g');
  const newString = string.replace(regex, replaceBy);
  return newString;
}
```

### Sources

- Elliot, E. (2016, March 26). Master the JavaScript Interview: What is a Pure Function? Medium. https://medium.com/javascript-scene/master-the-javascript-interview-what-is-a-pure-function-d1c076bec976
