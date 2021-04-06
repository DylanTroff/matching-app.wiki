## Heroku
Om mijn app te deployeer gebruik ik Heroku. Dit werdt door veel medestudenten aangeraden. En ik ben dit dus gaan gebruiken. Ik ben deze [tutorial](https://www.youtube.com/watch?v=imR9LlbG3pU) gaan volgen en kwam op de volgende problemen.

## .Env file
De eerste keer dat ik de link opende werkte de website. Het probleem ontstond bij het versturen of binnenhalen van informatie uit de database. Dit komt omdat de .env file waar deze informatie instaat niet gelezen wordt door Heroku. Hiervoor kan je bij je app naar instellingen gaan. Hie staat dan een knop die zegt "Reveal config vars". Hier kan je de keys en value's uit de .env file neerzetten.

![Heroku .env bestanden](https://github.com/DylanTroff/matching-app/blob/main/Images/Screenshot%202021-04-06%20at%2012.05.50.png)

## H12 error
Na het invullen van mijn gegevens in Heroku probeerde ik het opnieuw. Nog steeds liep de website vast en hij gaf de volgende foutmelding: ![error melding](https://github.com/DylanTroff/matching-app/blob/main/Images/Screenshot%202021-04-06%20at%2012.11.24.png)

De H12 error komt vaak op bij het versturen van grootte informatie. In mijn geval bij het versturen van een nieuw profiel naar de database. Het gekke is dat het ook gebeurt bij het inloggen. Wanneer er niks naar de database verstuurt wordt.. Ik heb tot op hede hier nog geen oplossing voor gevonden. :(