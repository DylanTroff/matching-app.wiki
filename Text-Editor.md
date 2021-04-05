## Brackets vs VSC
De text editor die ik al een anderhalf jaar gebruikte was Brackets. Dit is een makkelijk in gebruik code-editor. Deze werdt echter steeds vaker afgeraden. Daarom ben ik geswitcht naar Visual Studio Code (VSC). De eerste keer werken met VSH was voor mij vrij onduidelijk omdat er erg veel in 1x gebeurde. Daarom heb ik in het begin ook niet gekeken naar het aanpassen van bepaalde instellingen. Wat fijn is aan VSC is dat er een terminal in zit. Dit zorgt ervoor dat het samen in gebruik met Git er goed werkt. Je hoeft de terminal van je computer ook niet meer te gebruiken nu.

## Kleuren Thema's
Later heb ik toch gekeken naar andere kleur-thema's. Echter heb ik niks veranderd aan de kleuren van mijn VSH omdat ik nu al gewend was aan de startaard kleuren. Wel heb ik het dark-thema aangezet omdat ik dit zelf fijner vind dat het normale witte thema. (Maar dit is natuurlijk persoonlijke voorkeur 😊)

Naast de kleur-thema's heb ik verder niet veel veranderd omdat alles mij wel beviel. Wel heb ik *Word Wrap* aangezet. ```CTRL + Z  (*mac* Option + Z)``` Dit zorgt ervoor dat mijn tekst niet uitbeeld springt als mijn window te klein is. Dit was iets wat mij erg irriteerde en ik ben blij met deze aanpassing. 

##_Hier zie je de tekst uit het scherm lopen_
![Tekst loopt uit het scherm](https://github.com/DylanTroff/matching-app/blob/main/Images/slechteTekst.jpg)

##_Hier springt de tekst een regel naar onder als het niet meer past_
![Tekst verspringt](https://github.com/DylanTroff/matching-app/blob/main/Images/goedeTekst.jpg)

## Linterns en Formatters
Linters helpen je om onnodige code en errors te vinden. Vervolgens geven ze een optie over hoe je dit zou kunnen oplossen. Formatters scannen je code en zetten deze vervolgens netjes neer. Denk aan bijvoorbeeld het inspringen van code en nutteloze spaties. Dit zijn de Literns en Formatters die ik heb getest

### EsLint
Eslint was de eerste lintern die ik ging proberen. EsLint werkt vrij eenvoudig. Je installeert de package door ```npm i eslint``` in de terminal te typen. Vervolgens voer je een stappenplan uit. Hier geef je aan waar je ESlint voor wilt gebruiken en geef je jouw voorkeuren aan over bijvoorbeeld het gebruik in ' of ". 

Als dit allemaal is ingesteld scant Eslint je code. Vervolgens geeft hij de errors aan die hij vind en geeft hij de optie om deze op te lossen. In mijn geval waren dit meer dan 200 errors waarvan ik wist dat een groot gedeelte mij niet in de weg zat. Ik heb de optie om de errors ook niet gebruikt en heb ESlint gedeinstalleerd omdat ik het niet nodig vond.

Hier een afbeelding van de errors die hij toonde:
![Errors](https://github.com/DylanTroff/matching-app/blob/main/Images/error_eslint.png)

Ik kwam er na het korte gebruik van Markdownlint al snel achter dat ik gewoon geen fan ben van Linterns en ik heb ik het verdere verloop van mijn project ook geen linterns meer gebruikt

### Prettier
Prettier is erg makkelijk in gebruik. Ik ben er alleen geen fan van. Hij scant de code en laat deze vervolgens weer goed inspringen. Dit zorgde voor mij alleen maar voor onduidelijkheid...😅 Zeker als je in grootte bestanden aan het werk bent schoont prettier heel veel code tegelijkertijd op. Dit zorgde ervoor dat ik vaak lang moest zoeken naar code. 

Ik heb na prettier geen formatters meer geprobeerd omdat ik voor prettier al wist dat ik hier geen fan van ben. Na het gebruik van prettier werdt dit weer bevestigd.