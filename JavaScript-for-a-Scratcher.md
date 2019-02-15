# JavaScript for a Scratcher (more specifically my brother)

## basics
```js
// this is a comment; you can use it to explain your code

/*
this type of comment works across multiple lines

sheep
*/

console.log('posts stuff into the console; no one can see it but you though');

alert('displays stuff in a pop-up; kind of annoying though');
```

JavaScript usually doesn't care if you forget a semicolon, but you should use them just in case.

## Numbers and maths

```js
console.log(1);
console.log(1 + 1); // 2
console.log(1 - 1); // 0
console.log(2 * 3); // 6
console.log(10 / 4); // 2.5

// remainder of dividing 10 by 4 (called "modulo")
console.log(10 % 4); // 2

console.log(1 / 0); // Infinity
console.log(0 / 0); // NaN
// JavaScript doesn't care about division by zero errors, which can actually get rather troublesome. Be careful!

console.log(Math.sqrt(2)); // 1.4142135623730951
console.log(Math.floor(Math.PI)); // 3
console.log(Math.ceil(Math.PI)); // 4

console.log(Math.random()); // a random number from 0 to 1, including 0 but not including 1
console.log(Math.floor(Math.random() * 100)); // a random integer from 0 to 99
```

## variables

Variable names can use letters, numbers, underscores, dashes, and dollar signs. You can probably also use other characters that aren't on your keyboard like Chinese, but why? Variable names can't start with a digit.

```js
let variable; // making a new variable

variable = 'something'; // setting a variable

console.log(variable); // using a variable's value

variable = 2;
console.log(variable); // 2
variable = variable + 1;
console.log(variable); // 3
variable++; // (same as doing variable = variable + 1);
console.log(variable); // 4

variable = 0;
console.log(variable); // 0
variable += 0.1; // same as doing variable = variable + 0.1
console.log(variable); // 0.1
variable += 0.1;
console.log(variable); // 0.2
variable += 0.1;
console.log(variable); // 0.30000000000000004
// because numbers are stored in binary, decimals get all funky when you try to do exact maths with them
// this happens on Scratch as well
// this will annoy you one day
// be careful!

variable -= 3;
variable *= 6;
variable /= 1.2;
```

## lists

Arrays start at 0, so the first item would be `array[0]`, second is `array[1]`, and so on.

```js
let array = []; // a new, empty array
array.push(1); // add new item to array
console.log(array[0]); // 1

let arr2 = [1, 2, 3, 4, 5]; // you can put items in the array from the start
arr2.splice(2, 1); // deletes 1 item at position 2 (third item)
console.log(arr2); // [1, 2, 4, 5]
arr2.splice(2, 0, 'new item'); // inserts new item at position 2
console.log(arr2); // [1, 2, 'new item', 4, 5]

console.log(arr2.length); // 5
```

## if _ then _, if _ then _ else _

```js
if (condition) {
  code1
}

if (condition) {
  code1
} else {
  code2
}
```

## ask _ and wait / answer

```js
prompt('question')

prompt('question', defaultValue) // defaultValue is optional
```

`prompt` outputs whatever the user types, and you can use that value and store it in a variable or something.

```js
let answer = prompt('Type in a word that starts with a:');
while ('a' !== answer[0]) {
  answer = prompt('Actually type in a word that starts with a:', answer);
}
```