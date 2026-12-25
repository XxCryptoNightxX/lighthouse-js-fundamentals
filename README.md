# Lighthouse JavaScript Fundamentals

Four small JavaScript exercises covering conditionals, loops, functions, and coordinate changes. These are standalone files; there is no package installation, application server, or package test script.

## Run an exercise

Install Node.js, open a terminal in this checkout, and run the command for the file you want to study. The examples below are derived from the checked-in code; they are not a claim that an automated test suite has run.

| File | Topic and input | Command | Expected behavior |
| --- | --- | --- | --- |
| [Conditionals.js](Conditionals.js) | `whichSchool(age)` uses age thresholds; the file supplies ages 35, 8, and 14. | `node Conditionals.js` | Prints the questions and selects Lighthouse Labs, Elementary School, and Secondary School respectively. The `%c` formatting argument is intended for a browser console; presentation can differ in Node. |
| [ingredients.js](ingredients.js) | An array of eight ingredients, from eggs to bananas. | `node ingredients.js` | Prints the list forward with a `while` loop, forward again with a `for` loop, then backward from bananas to eggs. |
| [perfect_shot.js](perfect_shot.js) | `finalPosition(moves)` starts at `[0, 0]` and handles north, south, east, and west. | `node perfect_shot.js` | Defines the function without printing anything because the file has no example call. |
| [tinkering.js](tinkering.js) | `multiply(2, 4)` demonstrates a function and a return value. | `node tinkering.js` | Prints `8`. |

## Try a coordinate example

To see a result from `perfect_shot.js`, add this call at the bottom of your own working copy, then run `node perfect_shot.js`:

```js
console.log(finalPosition(['north', 'north', 'west']));
// Expected coordinates: [-1, 2]
```

North increases the second coordinate and west decreases the first. Try an empty move list, or pair north with south, and explain why both finish at `[0, 0]`. Values other than the four recognized direction strings are ignored by the current `switch` statement.

## Explore the boundaries

In a practice branch, add calls for `whichSchool(12)`, `whichSchool(13)`, `whichSchool(18)`, and `whichSchool(19)`. Predict the results before running them: Elementary School, Secondary School, Secondary School, and Lighthouse Labs. These exercises assume sensible inputs; they do not implement general input validation.
