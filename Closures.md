Bij andere codeer talen is het niet mogelijk om variabelen buiten een functie te gebruiken binnen een functie. Hier heeft Javascript echter een oplossing voor gevonden in de vorm van _Closures_. Closure zorgt ervoor dat een _inner-function_ toegang heeft tot een _outer-function_ variables. Het kan dan bij: 

- variabelen in de eigen scope, 
- variabelen in _outer-functions_
- Global variabelen

Ook wordt de laatste variabel die in het document staat gebruikt. Ookal staat deze buiten de functie. Te zien in het volgende voorbeeld:

```js
let myName = ‘Dylan’
function printName() {
	console.log(myName)
}
myName = ‘Robert’
printName()
```
Je zou nu verwachten dat hij de naam 'Dylan' toont. Dit is echter niet zo. De naam Robert wordt namelijk weergegeven ondanks dat deze buiten de functie staat. Dit is natuurlijk een leuk voorbeeld, maar niet waar closures echt voor worden gebruikt.

Waar closures echt vaak voor worden gebruikt is het gebruiken van een functie binnen een andere functie.
Hieronder een voorbeeld:
```js
function outer() {
   var b = 10;
   function inner() {
        
         var a = 20; 
         console.log(a+b);
    }
   return inner;
}
```
Hier zie je een functie met de naam outer die de variabelen b heeft en de functie inner terugstuurt. De inner functie beschikt over de variabelen a en kan ook bij de variabelen b. Dit komt omdat de variabelen b in de outer functie staat. Omdat de variabelen inner in de outer functie staat, kan deze bij de variabelen van de outer functie. Zo kan de som (a+b) teruggestuurd worden.



### bronnen
Learn Closures In 7 Minutes. (2019, December 3). [Video]. YouTube. https://www.youtube.com/watch?v=3a0I8ICR1Vg

Ram, P. (2019, August 29). A simple guide to help you understand closures in JavaScript. Medium. https://medium.com/@prashantramnyc/javascript-closures-simplified-d0d23fa06ba4#:%7E:text=A%20closure%20is%20a%20feature,function’s%20variables%20%E2%80%94%20a%20scope%20chain.&text=it%20has%20access%20to%20its,access%20to%20the%20global%20variables

