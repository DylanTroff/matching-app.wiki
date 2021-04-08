De scope is een belangrijk concept wat de bereikbaarheid van variables regelt. Als je code wil schijven in Javascript is het begrijpen van Scope erg belangrijk. De 2 belangrijkste soorten scopes zijn een _Local scope_ en een _Global scope_. Ik ga uitleggen wat het verschil is tussen deze 2:

## Local Scope
Bij een local scope is de variable gedeclareerd binnen de functie. Dit zorgt er ook voor dat buiten deze functie, de variabelen niet kan worden aangeroepen. Zodra de functie wordt aangeroepen zijn de variabelen zichtbaar en bruikbaar. Dit stop echter zodra de functie eindigt. Hier onder een voorbeeld van een local Scope
```js
if (true) {
  const message = 'Hello';
}
console.log(message); // ReferenceError: message is not defined
```
De message kan hier niet worden gevonden omdat de console.log niet binnen de functie kan kijken.

## Global scope
Bij een global scope is de variabelen toegankelijk vanuit elke plaats in je code. Zo'n variabelen noem je een _global variable_. Deze variabelen kan je vervolgens in elke functie aanroepen. Dit ziet er in zijn werk als volgt uit:

```js
Var userName = "Bill";
   function showUserName() {
            alert(userName);
      };
showUserName();// display Steve
```
Hier staat de variabelen dus buiten de functie. Deze kan je vervolgens weer aanroepen binnen alle functies waarin je dit zou willen.

### Bronnen
Davran, S. (2020, February 2). Understanding Local Scope in JavaScript - Level Up Coding. Medium. https://levelup.gitconnected.com/javascript-fundamentals-local-scope-5841690ea6aa

Pavlutin, D. (2020, April 24). A Simple Explanation of Scope in JavaScript. Dmitri Pavlutin Blog. https://dmitripavlutin.com/javascript-scope/