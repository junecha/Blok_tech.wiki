## Wat is een scope in JavaScript
Scope is de toegankelijkheid van variables, functions en objects op een bepaald stukje in je code. Dus scope bepaalt in hoevere je variables, functions en objects zichtbaar zijn in bepaalde stukken in je code.

## Scope in Javascript
Er zijn in Javascript twee verschillende vormen van scopes.
* Global scope
* Local scope

Variables die in een function defined zijn, zitten in de local scope en variables buiten een function zitten in de global scope. Elke function die gemaakt wordt, wordt een nieuwe local scope.

### Global scope
Wanneer je begint met het schrijven van JavaScript, zit je al in de global scope, er is dus eigenlijk maar één global scope in een JavaScript document. Een variable is in de global scope als het buiten een functie defined is.

```Javascript
// Deze scope is by default al in de global scope
let name = Chun
```
Je kunt de variables in de global scope in elk andere scope veranderen.

```Javascript
// Global scope
const name = Chun

console.log(name) // logs 'Chun'

function logName() {
  console.log(name) // const 'name' is overal accessible omdat name in de global scope is defined
}

console.log(name) // logged nog steeds 'Chun'
```
### Local scope
Variables die binnen een function zijn defined, zijn local scopes.

```javascript
// Global scope
function randomFunction() {
  // Local scope #1
  function anotherRandomFunction() {
    // Local Scope #2
  }
}

// Global scope
function anotherFunction() {
  // Local scope #3
}
// Global scope
```

## Block statements
Statements zoals `if` en `switch` condition of `for` en `while` loops heten block statements. Deze block statements creeën geen nieuwe scopes zoals een function. Variables die in een block statement worden aangemaakt, blijven in deze scope context.

```javascript
if (true) {
  // Deze 'if' statement creeërt geen nieuwe scope
  const name = 'Chun' // Const name is nog steeds in de global scope
}

console.log(name) // Logged nog steeds 'Chun'
```
Door ES6 zijn er wel een aantal dingen veranderd aan de scopes.

```javascript
if (true) {
  // if conditional block creeërt nog steeds geen scope
  
  // name is in de global scope door de 'var' keyword
  var name = 'Chun'
  //likes in de local scope door de 'let' keyword
  let likes = 'eating'
  // food is in de local scope door de 'const' keyword
  const food = 'food'
}

console.log(name) // logs 'Chun'
console.log(likes) // Uncaught ReferenceError: likes is not defined
console.log(skills) // Uncaught ReferenceError: food is not defined
```
`De global scope blijft leven zolang de applicatie blijft runnen. De local scope leeft pas als functions called en executed worden.`


## Bronnen
* Ahmed, H. A. (2017, 15 februari). Understanding Scope in JavaScript. Geraadpleegd op 13 april 2020, van https://scotch.io/tutorials/understanding-scope-in-javascript#toc-what-is-scope-
* Nederlof, P. N. (z.d.). Objecten in javascript - Scope. Geraadpleegd op 13 april 2020, van https://peterned.home.xs4all.nl/tutorial/scope.html