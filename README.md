# PodiumMaestro

*Van plattegrond tot première*

Een opstellingsplanner voor harmonie, fanfare, brassband, bigband en symfonieorkest. Je geeft het podium en de bezetting op en krijgt een plattegrond op schaal, die ook in 3D te bekijken is. Alles draait in de browser, zonder account en zonder server.

## Wat kan het

**Lint**
- Alle opties op vier tabbladen: Podium, Bezetting, Opstelling, en Zaal en licht
- Klik je iets op het podium aan, dan verschijnt er een eigen tabblad bij

**Plattegrond**
- Podium op breedte, diepte of oppervlakte, in drie vormen
- 45 instrumenten, met aantal, rij en partij
- Nummering per sectie van links naar rechts of andersom, en desgewenst een eigen partij per speler
- Rijen in een boog of helemaal recht
- Rijafstand, stoelbreedte en ruimte tussen de stoelen apart instelbaar, met uitvullen van de rij als losse optie
- Verhogingen per rij of vrij getekend
- Spelers naar een andere plek of rij slepen: de rijen schuiven op en alles beweegt mee met de bocht en de rijafstand
- Spelers draaien en een naam geven, of een ledenlijst uit Excel plakken
- Waarschuwing als iemand buiten het podium of half op een verhoging staat

**3D-beeld**
- Realistische of gewone figuren, in blauw kostuum met gele stropdas of in het zwart
- Concertzaal, theater, kerk, repetitielokaal of neutrale studio
- Zeven lichtstanden, zelf bij te regelen, met lessenaarlampjes en volgspot
- Gloed, scherptediepte en een cameravlucht door de zaal

**Uitvoer**
- Pdf op schaal, op A4 of A3, met orkestnaam, logo, zaalbeeld, bezettingslijst en materiaallijst
- PNG, SVG, 3D-foto en een JSON-bestand om later verder te werken

## Starten

De pagina laadt eigen bestanden uit de map `fig` en werkt daarom niet door dubbelklikken op `index.html`. Start een kleine webserver in deze map:

```bash
python3 -m http.server 8000
```

Open daarna http://localhost:8000 in je browser.

Er is internet nodig, omdat de bibliotheken en het lettertype van een CDN komen. Voor het 3D-beeld is een browser met WebGL 2 nodig. Bouwen of installeren hoeft niet.

## Bestanden

| Bestand | Inhoud |
|---|---|
| `index.html` | De hele toepassing: opmaak, stijl en code |
| `fig/figuren.json` | Vormen en skeletten van de realistische muzikanten |
| `fig/*.jpg`, `fig/*.webp` | Texturen van kleding, gezichten en haar |
| `fig/LICENSE.txt` | Licentie van Microsoft Rocketbox |

## Opslag

De laatste opstelling en het logo staan in de lokale opslag van je browser. Er wordt niets verstuurd. Bewaar een opstelling als JSON om hem op een ander apparaat te openen.

## Gebruikt werk van anderen

| Onderdeel | Licentie |
|---|---|
| [Microsoft Rocketbox](https://github.com/microsoft/Microsoft-Rocketbox), aangepaste figuren en texturen | MIT |
| [three.js](https://github.com/mrdoob/three.js) | MIT |
| [postprocessing](https://github.com/pmndrs/postprocessing) | Zlib |
| [GSAP](https://gsap.com/standard-license) | Standaardlicentie van GSAP, gratis |
| [jsPDF](https://github.com/parallax/jsPDF) | MIT |
| [svg2pdf.js](https://github.com/yWorks/svg2pdf.js) | MIT |
| [Inter](https://github.com/rsms/inter) | SIL Open Font License |

De vormgeving is geïnspireerd op [Arc It Up](https://arcitup.com), een opstellingstool van John Mange. Er is geen code van overgenomen.
