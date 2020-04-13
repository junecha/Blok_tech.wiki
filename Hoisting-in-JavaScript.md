## What is hoisting in Javascript
Wanneer JavaScript je code compiled, worden alle `var` declarations boven aan gezet in hun desbetreffende functions/local scopes of helemaal bovenaan in de global scope ongeacht waar deze variable declared zijn. Dit wordt er dus bedoelt met 'Hoisting'. Een kleine reminder is dat dit niet letterlijk gebeurd in je code, maar de manier is hoe JavaScript door je code heen leest.

```javascript
console.log(myName)
var myName = 'Chun' // Logs undefined
``` 
In dit geval zou je verwachten dat er 'Chun' gelogged wordt naar aanleiding van wat er hierboven net gezegd is. In dit geval is de value van myName niet gehoist, maar de variable declaration. Dit is wat er gebeurd achter de schermen:
```javascript
var myName;
console.log(myName)
myName = 'Chun' // In dit geval is myName nog steeds leeg dus undefined, maar bestaat myName toch wel.
```
In dit voorbeeld hebben we `var` gebruikt en komt `undefined` uit, maar wat als we ES6 gebruiken en keywords zo als `let` en `const` gebruiken. Zoals we hebben besproken in scope, kan je variables accessen door bijv `window.myName` aan te roepen en de value 'Chun' krijgen. We hadden dus ook al gezegd dat `let` en `const` beide in de local scope zitten dus is het niet meer mogelijk om `window.myName` aan te roepen om de value 'Chun' te krijgen. In dit voorbeeld zien we weer dat we het keyword `var`gebruiken om myName1 te declareren, maar ook nog steeds na dat het wordt aangeroepen. Hier zie je dat bij het keyword `var` undefined uit komt en bij `let` en `const` error: myName is not defined uit komt in de global scope.

```javascript
console.log('1a', myName1); // undefined
if (1) {
 console.log('1b', myName1); // undefined
 var myName1 = ‘Chun’;
}
console.log('2a', myName2); // error: myName2 is not defined
if (1) {
    console.log('2b', myName2); // undefined
    let myName2 = 'Chun';
}
console.log('3a', myName3); // error: myName3 is not defined
if (1) {
    console.log('3b', myName3); // undefined
    const myName3 = 'Chun';
}
```

## Bronnen
Sandhu, S. S. (2018, 27 augustus). What is Hoisting in JavaScript? Geraadpleegd op 13 april 2020, van https://medium.com/javascript-in-plain-english/https-medium-com-javascript-in-plain-english-what-is-hoisting-in-javascript-a63c1b2267a1



