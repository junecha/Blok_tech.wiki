## What is context in JavaScript
We hebben net [Scope](https://github.com/ChunningTatum/Blok_tech/wiki/Scope) behandeld en nu komt context, wat best met elkaar verward kan worden. Bij context wordt er vaak de value `this` gebruikt om naar een bepaalde context te verwijzen. Het verschil tussen scope en context is dat scope verwijst naar de visibility van varibles en context verwijst naar de value van `this` in dezelfde scope. In de global scope is het Window object altijd de context (dus `this`)
```javascript
// Logs Window { 'insert a lot of window properties'}
console.log(this)

function logFunction() {
  console.log(this)
}
// Logs Window { 'insert a lot of window properties'}
// logFunction is niet een property van een object, dus logged het de object waar hij binnen in zit (window is de object)
logFunction()
```
De context wordt de object van de method waar het zich in bevindt.
```javascript
class User {
  logName() {
    console.log(this)
  }
}
// User is in dit geval het object waar context verwezen wordt. logName verwijst met 'this' naar de context waar hij in zit
(new User).logName() // Logs User {}
```

De value van een context zich anders gedragen als je je function called met het keyword `new`.
```javascript
function logFunction() {
  console.log(this)
}

new logFunction() // Logs logFunction{}
logFunction() // Logs window object
```

## Bronne 
Ahmed, H. A. (2017, 15 februari). Understanding Scope in JavaScript. Geraadpleegd op 13 april 2020, van https://scotch.io/tutorials/understanding-scope-in-javascript#toc-what-is-scope-