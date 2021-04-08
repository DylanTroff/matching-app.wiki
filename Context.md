## Wat is context?
Context werkt samen met objecten. Als er veel gewerkt wordt met javascript is het begrijpen van het ```this``` sleutelwoord er handig. Wanneer dit woord gebruikt wordt verwijst dat naar een object waarbij een functie hoort. 

Zo ziet dit eruit in gebruik
```js
function show() { 
console.log(this);
show();
```
```js
let dog = {
 sound: ‘woof’
 talk: function() {
 console.log(this.sound)
 }
}
dog.talk()
```

Door de _punt notatie_ te gebruiken zoals in het onderste stukje code verwijst ```this``` naar alles aan de linkerkant van de punt

## Call
Wanneer je een functie wilt aanroepen waarbij je een specifiek object wilt geven om aan ```this``` te verwijzen gebruik je de call methode.

Hier in de onderstaande code beter te zien.
```js
var zegNaam = () ={
 console.log(‘Mijn naam is ’ + this.naam);
});
var dylan = {
naam: ‘Dylan’, 
leeftijd: 19
};
```
Wanneer we nu het object _dylan_ willen aanroepen in de sayName function kunnen we dit als argument meegeven met de call methode. Dit ziet er zo uit
```js
zegNaam.call(dylan)
```
Nu krijgt de gebruiker 'Mijn naam is Dylan' te zien

## Apply
De apply methode werkt bijna hetzelfde als de call methode. Het verschil is dat we met apply een collection of hele array kunnen meegeven.

```js
var zegNaam = function(taal1, taal2, taal3) {
 console.log(‘Ik ken’ + taal1 + ‘ , ’+  taal2 + ‘ en ’+ taal3‘.’);
};
var talen = [‘JavaScript’, ‘Ruby’, ‘Python’]
zegNaam.apply(talen)
```

Nu krijgt de gebruiker terug 'Ik ken Javascript, Ruby en Python'

### Bronnen
Cunningham, L. (2020, November 12). Understanding Context in JS - The Startup. Medium. https://medium.com/swlh/understanding-context-in-js-eceb5ef1fa75