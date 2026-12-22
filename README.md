# Strandvolley

3D-strandvolleybal in de browser. Maak je eigen poppetje met naam en rugnummer en speel 1 tegen 1 of 2 tegen 2, met maximaal vier spelers op één scherm of tegen de computer.

## Online zetten met GitHub Pages

Ga in deze repo naar Settings, Pages. Kies bij Branch `main` en `/ (root)` en klik op Save. Na een paar minuten staat het spel op `https://twan2017.github.io/Strand-volleybal/`.

## Installeren als app

- Chrome of Edge op een computer: klik op het installatie-icoon in de adresbalk.
- Android: menu, App installeren.
- iPhone of iPad: Deel, Zet op beginscherm.

Na de eerste keer openen werkt het ook zonder internet.

## Besturing

| | Lopen | Springen | Slaan |
|---|---|---|---|
| Toetsenbord 1 | WASD | spatie of rechtermuisknop | F of linkermuisknop |
| Toetsenbord 2 | pijltjes | punt | Enter |
| Joy-Con dwars | stick | onderste knop | andere knoppen |
| Joy-Con rechtop | stick | L of R | zwaaien of ZL/ZR |

Houd slaan ingedrukt om onder de bal te blijven staan en alleen te mikken.

Slaan door te zwaaien werkt in Chrome of Edge op een computer, met Joy-Cons van de eerste Switch die via bluetooth gekoppeld zijn. Klik in het spel op "Bewegingsbesturing koppelen".

Online spelen met een spelcode werkt alleen in de versie op claude.ai, niet in deze web-app.

## Techniek

Gewone HTML en JavaScript, zonder bouwstap. Het 3D-beeld gebruikt [three.js](https://threejs.org) r160 (MIT-licentie, `three.min.js`).
