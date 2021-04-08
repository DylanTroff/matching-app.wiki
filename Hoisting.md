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

## Functie hoisting
Net als variabelen werkt hoisting ook op functie declaraties. Hij verplaats deze namelijk naar de bovenkant van het script.
```js
let x = 20,
    y = 10;

let result = add(x,y);
console.log(result);

function add(a, b){
return a + b;
}
```
In de code hierboven roept de gebruiker de _add()_ functie aan voordat deze gedeclareerd wordt. Echter geeft dit geen foutmelding omdat de code uitgevoerd wordt zoals hieronder te zien:
```js
function add(a, b){
    return a + b;
}

let x = 20,
    y = 10;

let result = add(x,y);
console.log(result);
```

### bronnen
Hoisting in JavaScript Explained in (About) 5 Minutes. (2018, January 29). [Video]. YouTube. https://www.youtube.com/watch?v=AplVrrwY1TI

JavaScript Hoisting Explained By Examples. (2020, April 30). JavaScript Tutorial. https://www.javascripttutorial.net/javascript-hoisting/
