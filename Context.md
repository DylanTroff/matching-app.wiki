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