## Execution context
Om closures te begrijpen zijn er een aantal dingen die je eerst moet weten om closures te begrijpen en een daarvan is de `Execution Context`. De execution context verwijsd naar de scope en niet naar de context. Omdat JavaScript een single-threaded languag is, kan het maar een taak tegelijkertijd uitvoeren, de rest van de taken worden in een rij gezet die de Execution Context heet. Dus alles in de global scope wordt als eerst in de execution context gestopt. Dan wordt elke function die gecalled wordt, in de context van de execution context gezet, hetzelfde gebeurdt wanneer er een functie binnen een andere functie gecalled wordt.
`Elke function creeërt zijn eige execution context.`
Wanneer de browser klaar is met de code in de context, zal het uit de execution context gezet worden en wordt de status van de huidige context van de execution context naar de parrent context gezet. De execution context heeft twee fases van creation en code execution.

## Creation Phase
De eerste fase is de creation fase wanneer een function called is maar de code nog niet wordt uitgevoerd. Er kunnen dan drie dingen gebeuren in de creation fase.
* Het creeëren van een Variable (Activation) Object 
* Het creeëren van een Scope Chain
* De value van de context bepalen (`this`)

### Variable Object
De Variable Object bevat alle variables, functions en andere declarations die in een bepaalde branch van de execution context zijn defined. Wanneer een function is called, worden alle resources gescanned voor functions arguments, variables en andere declarations. Dit alles gestop in een object wordt dus de Variable Object genoemd. 
```javascript
'variableObject': {
  // Bevat alle function argumenten, inner variables en function declarations
}
``` 

### Scope chain
In de Creation fase van de execution context, is de scope chain pas created na de [variable object](Closures-in-JavaScript#Variable-Object). De scope chain bevat de variable object. De scope chain wordt gebruikt om variables op te lossen. Wanneer de scope chain gevraagd wordt om een variable op te lossen, zal JavaScript altijd beginnen met de meest inner geneste code en springt dan steeds verder omhoog in de parent scope totdat het vindt wat de script naar zocht. De scope chain kan defined worden als een object met meerdere variabelen in zijn eigen execution context met alle andere execution context van zijn parents. Een object die een hele boel andere objects bevat.

```javascript
'scopeChain': {
    // Bevat zijn eigen object variabelen en object variabelen van zijn parent in de execution context
}
``` 
### De Execution Context Object
De execution context object is een abstract object

```javascript
executionContextObject = {
    'scopeChain': {}, // Bevat zijn eigen object variabelen en object variabelen van zijn parent in de execution context
    'variableObject': {}, // Bevat alle function argumenten, inner variables en function declarations
    'this': valueOfThis
}
``` 
### Code Exection Phase
In de tweede fase van de execution context, dus de code execution phase, worden andere values toegewezen en wordt de code uitgevoerd.

## Lexial scope
Lexial scope is dat er in een nested groep van functions, de inner functions toegang hebben tot de variabelen en andere resources van de parent scope. Dit betekent dat de child functions 'lexically' gebonden zijn naar de execution context van de parent. De lexical scope wordt ook wel de Static Scope genoemd.

```javascript
function grandfather() {
    var name = 'Chun'
    // Likes is hier niet toegankelijk
    function parent() {
        // name is hier accessible
        // Likes is hier niet toegankelijk
        function child() {
            // diepste level van de scope chain
            // name is ook hier accessible
            var likes = 'eating';
        }
    }
``` 
In dit voorbeeld betekent dus dat de variable `name` door elke child van grandFather called kan worden, maar like kan alleen vanaf de child function gecalled worden.


## Closures
De concept van closures is gerelateerd naar Lexical Scope. Een closure is gemaakt wanneer de meest inner function toegang probeerd te krijgen van de scope chain van de parent(s). Closures hebben hun eigen scope chain, the scope chan van de parents en de global scope.

```javascript
1: let a = 3
2: function addTwo(x) {
3:   let ret = x + 2
4:   return ret
5: }
6: let b = addTwo(a)
7: console.log(b)
```
1. Op lijn 1 declaren we een variable `a` in de global execution context en geven we het een value van 3.
2. Lijn 2 tot en met 5. We declaren op lijn 2 een variable met de naam `addTwo` in de global execution context en geven het een function defenition. Alles wat er tussen de twee brackets staan, wordt assigned naar `addTwo`. Deze code wordt niet direcht uitgevoerd, het wordt alleen in de memory gezet als deze later wordt gecalled.
3. Op lijn 6 declaren we een nieuwe variable in de global execution context en noemen we het `b`, deze krijgt gelijk de value `undefined`
4. Daarna zien we nog steeds op lijn 6 een assignment operator. We gaan dus een nieuwe value aan `b` geven. Daarna zien we een function die gecalled wordt (`(..)` laat zien dat er een function gecalled wordt.). Elke function returned altijd iets, wat het ook is, dat wordt aan de variable `b` gegeven.
5. JavaScript kijkt dan in de global execution context voor een variable `addTwo`. Er is ook nog een `a` variable als argument toegewezen aan de function, dus zoekt JavaScript naar de variable `a` in de global exection context en ziet dat het de value `3` heeft, dus wordt deze mee gegeven in de argument. 
6. Nu zal de execution context switchen. Een nieuwe local execution context wordt gecreeërd genaamd 'addTwo execution context'. Deze execution context wordt gepushed naar de call stack.
7. JavaScript ziet een nieuwe variable `x` declared is in de local execution context. Omdat de value `3` als argument is gegeven, zal de variable `x` de value `3` krijgen.
8. Nu is er een nieuwe variable `ret` declared in de local execution context met de value undefined.
9. Eerst kijkt JavaScript naar de variable `x`. Daarvoor kijkt het eerst in de local execution context en daar vindt het de value `3`. Dan ziet JavaScript dat de `+` en value `2`. Dat wordt uitgevoerd en krijgt de variable `ret` de value `5` mee.
10. Op lijn 4 wordt de value van `ret` returned. in de local execution context ziet JavaScript dat de value van `ret` `5` is. De function returnd dan `5` en de function eindigd hier.
11. Omdat de function hier eindigd, wordt de local execution context destroyed. De variables `x` en `ret` zijn dan ook uit de memory gehaald. Deze context is dus uit de call stack gehaald en wordt als value returned in de calling context. Hier is de calling context dus de global execution context, omdat de functie `addTwo` van de global execution context is gecalled.
12. Nu we weten dat `addTwo` een value heeft, wordt deze naar de variable `b` mee gegeven.
13. En op lijn 7 wordt `5` in de console geprint.

```javascript
let c = 4
function addX(x) {
  return function(n) {
     return n + x
  }
}
const addThree = addX(3)
let d = addThree(c)
console.log('example partial application', d) // Prints number 7
```
1. We declareren een adder function `addX` dat een parameter nodig heeft `(x)` en deze returned dan een andere function.
2. De returned function neemt ook een parameter en telt daar de de variable `x` erbij.
3. De variable `x` is onderdeel van de closure. Wanneer de variable `addThree` declared wordt in de local context, wordt het assigned in een function definition and een closure. Deze closure bevat de variable `x`.
4. Dus wanneer `addThree` gecalled en executed wordt, heeft het toegang bij de variable `x` van zijn closure en de variable `n` die al als een argument werd doorgegeven en daarom als som terug gegeven kan worden.

`The closure is a collection of all the variables in scope at the time of creation of the function.`
`The way I will always remember closures is through the backpack analogy. When a function gets created and passed around or returned from another function, it carries a backpack with it. And in the backpack are all the variables that were in scope when the function was declared.` 

## Bronnen
* de Meulder, O. (2020, 14 februari). I never understood JavaScript closures - DailyJS. Geraadpleegd op 13 april 2020, van https://medium.com/dailyjs/i-never-understood-javascript-closures-9663703368e8
* Ahmed, H. A. (2017, 15 februari). Understanding Scope in JavaScript. Geraadpleegd op 13 april 2020, van https://scotch.io/tutorials/understanding-scope-in-javascript#toc-what-is-scope-





