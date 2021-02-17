
# Chapter 15
### Event handlers
 Met een eventlistener kan je een object een opdracht meegeven bij een bepaalde Trigger. Deze trigger kan verschillen van Click, hover etc.
Eventlisteners luisteren en werken alleen als de actie in de context van het object gebeurt. Zo ga je naar de volgende pagina als je op een link klikt en niet als je op de hele pagina klikt.

### Default actions
Veel events hebben een standaard actie die ze uitvoeren. Zo ga je bij het klikken van een link achter de link aan. En als je de toets *pijltje naar beneden* indrukt, scrolt het scherm naar beneden.
Mocht je deze acties niet willen hebben kan de gebruiker kiezen om via preventDefault zijn eigen sneltoetsen te gebruiken. Probeer dit wel te voorkomen als je geen goede reden hebt

# Chapter 18
Wanneer jij een web browser wilt bekijken begint de browser met het zoeken naar deze server:
GET /18_http.html HTTP/1.1
Host: eloquentjavascript.net
User-Agent: Your browser's name
op poort 80. De standaard poort voor HTTP

De server antwoordt vervolgens door de zelfde connectie.
Vervolgens laad de browser de webpagina
