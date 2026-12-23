# Strandvolley

3D-strandvolleybal in de browser. Maak je eigen poppetje met naam en rugnummer en speel 1 tegen 1 of 2 tegen 2, met maximaal vier spelers op één scherm of tegen de computer.

## Online zetten met GitHub Pages

Ga in deze repo naar Settings, Pages. Kies bij Branch `main` en `/ (root)` en klik op Save. Na een paar minuten staat het spel op `https://twan2017.github.io/Strand-volleybal/`.

## Installeren als app

Klik in het spel op "App installeren". Verschijnt er geen venster, dan staat er uitleg voor jouw toestel.

- Chrome of Edge op een computer: klik op het installatie-icoon in de adresbalk.
- Android: menu, App installeren.
- iPhone of iPad: Deel, Zet op beginscherm.

Na de eerste keer openen werkt het ook zonder internet.

## Besturing

Druk op **+** (op het toetsenbord, op een Joy-Con of op het scherm) voor uitleg met tekeningen. Het spel pauzeert dan.

| | Lopen | Springen | Slaan |
|---|---|---|---|
| Toetsenbord 1 | WASD | spatie of rechtermuisknop | F of linkermuisknop |
| Toetsenbord 2 | pijltjes | punt | Enter |
| Joy-Con dwars | stick | onderste knop | andere knoppen |
| Joy-Con rechtop | stick | L of R | zwaaien of ZL/ZR |

Houd slaan ingedrukt om onder de bal te blijven staan en alleen te mikken.

Beweging zet je aan of uit bij Instellingen, bij Joy-Cons of in het pauzemenu.

Slaan door te zwaaien werkt in Chrome of Edge op een computer, met Joy-Cons van de eerste Switch die via bluetooth gekoppeld zijn. Klik in het menu op "Joy-Cons".

## Online spelen

Klik op "Online" en dan op "Potje maken" en stuur de link of de code van vier letters naar je vrienden. Staan ze in het menu, klik dan op "Spelen". De computers verbinden rechtstreeks met elkaar (WebRTC); de gratis server van PeerJS helpt alleen bij het vinden van elkaar. Sommige school- en bedrijfsnetwerken houden zulke verbindingen tegen.

## Techniek

Gewone HTML en JavaScript, zonder bouwstap. Het 3D-beeld gebruikt [three.js](https://threejs.org) r160 (MIT-licentie, `three.min.js`). Online spelen gebruikt [PeerJS](https://peerjs.com) 1.5.4 (MIT-licentie, `peerjs.min.js`).
