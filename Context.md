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
Wanneer je een functie wilt aanroepen waarbij je een specifiek object wilt geven om aan ```this``` te verwijzen gebruik je de call methode