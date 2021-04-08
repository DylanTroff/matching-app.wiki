Hoisting gaat over hoe Javascript omgaat met variabelen die jij hebt gedeclareerd. Hoisting is het gedrag van Javascript waar declaraties naar het begin van de scope worden verplaatst. Hiermee kan iemand dus een variabelen gebruiken, voordat deze is gedeclareerd. Hoisting zorgt er dus voor dat het niet uitmaakt in welke volgorde je code in de global scope neerzet, het kan gewoon gebruikt worden.

## Variabelen hoisting
De gebruiker heeft de volgende code in zijn of haar bestand staan
```js
console.log(counter); // undefined
var counter = 1;
```
Nu verwacht je dat 'counter' undefined zou zijn omdat deze pas wordt gedeclareerd nadat deze wordt aangeroepen. Dit is echter niet zo. Javascript schuift namelijk de declaratie naar boven. De code ziet er in werking dus zo uit:
```js
var counter;

console.log(counter); // undefined
counter = 1;
```