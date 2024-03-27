# Maandag 25 maart
## Analyseren
### Can I use

Op maandag ben ik gestart met HTML- en CSS-element te checken in "can I use" om te kijken welke elementen worden gesupport door welke browser. Bij elke element dat ik heb gecheckt heb ik een mogelijke oplossing of een ander element gezocht die beter gesupport wordt door browsers.

<img width="800" alt="Scherm­afbeelding 2024-03-25 om 10 23 45" src="https://github.com/lisavanmansom/the-web-is-for-everyone-interactive-functionality/assets/144007419/c4b99542-1bfa-4c2e-9dfe-cfe4bfe59285">
 
Onerror wordt gebruikt als fallback de img niet kan worden gelaadt, als dit element niet wordt ondersteund door de browser dan kan er if + else statement.

<img width="800" alt="Scherm­afbeelding 2024-03-25 om 10 32 41" src="https://github.com/lisavanmansom/the-web-is-for-everyone-interactive-functionality/assets/144007419/ed34dc91-e688-4a2e-9503-03d3846d1c86">

Masonry wordt gebruikt voor grids, het wordt door geen enkele browser gesupport, het heeft een automatische fallback van een grid maar dan krijg je niet het masonry resultaat. Om het resultaat van Masonry te krijgen kan het ook via een column property.

<img width="800" alt="Scherm­afbeelding 2024-03-25 om 10 46 45" src="https://github.com/lisavanmansom/the-web-is-for-everyone-interactive-functionality/assets/144007419/8e933a36-66aa-4bf2-96b0-5e3f9ae909d6">

Text decoration wordt gedeeld gesupport door browsers wat opmerkelijk is, om het gewenste eindresultaat te krijgen werkt het over het algemeen wel, als het niet werkt kan je opdelen in verschillende regels styling.

<img width="800" alt="Scherm­afbeelding 2024-03-25 om 10 40 37" src="https://github.com/lisavanmansom/the-web-is-for-everyone-interactive-functionality/assets/144007419/34a49d43-1b52-4e38-84aa-ed259e20bf43">

Scrollbar wordt ook gedeeld gesupport door browsers, vaak krijg je de scrollbar die de browser meegeeft en kan je het zelf via css later aanpassen.

# Dinsdag 26 maart
## Bouwen
### Progressive enhancement root

In mijn root heb ik mijn gradients in oklch gezet, omdat het niet door elke browser wordt gesupport heb ik @supports gebruikt, hierdoor als het niet wordt gesupport gaat die naar de fallback die in de root staat zodat er wel nog een gradient staat en niet een wit scherm.

```
@supports ( background: linear-gradient(in oklch, red 0 0) ) {
  :root {
    --gr-method: linear-gradient(0deg in oklch, rgba(27, 18, 69, 1) 0%, rgba(62, 17, 125, 1) 100%);
    --gr-statistics: linear-gradient(0deg in oklch, rgba(27,112,112,1) 0%, rgba(33,155,155,1) 100%);
    --gr-testing: linear-gradient(0deg in oklch, rgba(27,61,112,1) 0%, rgba(33,89,155,1) 100%);
    --gr-profile: linear-gradient(0deg in oklch, rgba(180,87,81,1) 0%, rgba(240,119,93,1) 100%);  
  }
}
```
