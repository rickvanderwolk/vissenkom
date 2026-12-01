# Vissenkom

<img src="assets/preview4-optimized.png" width="77%" alt="De vissenkom" /> <img src="assets/preview5-optimized.png" width="20%" alt="De controller op een telefoon" />

Een virtuele vissenkom die je fysieke aanwezigheid vereist.

- [Hoe werkt het?](#hoe-werkt-het)
- [Lokaal draaien](#lokaal-draaien)
- [Zelf hosten](#zelf-hosten)
- [Configuratie (optioneel)](#configuratie-optioneel)
- [Credits](#credits)

## Hoe werkt het?

### Introductie

Vissenkom bestaat uit drie onderdelen: een server (draait op de achtergrond), een display (de vissenkom zelf) en een controller (de afstandsbediening). Het display draait op (maximaal) één apparaat en toont de kom met een QR-code. Scan de code met je telefoon om de controller te openen en acties uit te voeren. De QR-code is maximaal één uur geldig — daarna moet je terug naar de kom om hem opnieuw te scannen.

### Ecosysteem

Vissen leven in de kom en moeten eten om in leven te blijven. Ze kunnen ziek worden en elkaar besmetten, dus genees ze op tijd door medicijnen te geven. De omgeving (zoals temperatuur, pomp en andere factoren) heeft invloed op hun gezondheid en gedrag.

Met de optie `fishSpecies` (standaard uit, zie [Configuratie](#configuratie-optioneel)) is elke vis er één van acht soorten, met een eigen lichaamsvorm, staart, vinnen en patroon:

- **Gewone vis**, **Slanke danio**, **Kogelvis**, **Maanvis**, **Sluierstaart**, **Meerval**, **Pijlvis** en **Zeilvis**
- Daaroverheen komt een patroon: effen, strepen, stippen, tweekleurig of een zadelvlek

Soort en patroon worden afgeleid uit de naam en kleur van de vis. Dezelfde vis ziet er dus op elk scherm en na elke herstart precies hetzelfde uit. De soort staat ook onder het naamlabel in de kom. Staat de optie uit, dan zien alle vissen er uit zoals vroeger.

Vissen vertonen uiteenlopend gedrag:
- **Schooling**: samenzwemmen met andere vissen
- **Jagen**: achtervolgen van andere vissen
- **Territoriaal**: een gebied verdedigen tegen indringers
- **Bodem zwemmen**: rondhangen bij de bodem
- **Muren volgen**: zwemmen langs de wanden van de kom
- **Rusten**: even stilhangen
- **Dansen**: enthousiast zwemmen (vooral tijdens discomodus)
- **Speels**: rondspringen en dartelen
- **Nieuwsgierig**: interesse tonen in de pomp of andere objecten
- **Verbergen**: schuilen achter decoratie
- **Drijven**: lui aan het oppervlak hangen
- **Springen**: energiek op en neer

### Interactie

Via de controller kan je o.a.:
- **Vissen toevoegen**: voeg nieuwe vissen toe aan de kom
- **Voer geven**: houd je vissen in leven
- **Medicijnen toedienen**: genees zieke vissen
- **Pomp aan- / uitzetten**: regel de watercirculatie
- **Verwarming aan- / uitzetten**: pas de watertemperatuur aan
- **Tikken op de kom**: laat de vissen schrikken
- **Hengel**: gooi een hengeltje uit en probeer een vis te vangen
- **Speelbal**: gooi een bal in het water waar vissen mee kunnen spelen
- **Discomodus**: feestverlichting

## Lokaal draaien

1. Clone project:
```
git clone https://github.com/rickvanderwolk/vissenkom.git
```

2. Ga naar de map:
```
cd vissenkom
```

3. Installeer dependencies:
```
npm install
```

4. Start de server:
```
npm start
```

5. Open je browser:

Ga naar http://localhost:3000

## Zelf hosten

Je kunt een vissenkom op je eigen server draaien. Hiervoor heb je Node en NPM nodig. Wil je snel starten? Hieronder staat hoe je in een paar minuten een vissenkom opzet met Railway.

[![Deploy on Railway](https://railway.app/button.svg)](https://railway.com/deploy/YlW9Ln)

1. Deploy: Klik op de knop hierboven (login of maak een account aan en klik op deploy)
2. Maak beschikbaar via internet: Na deployment, ga naar je service → **Settings** → **Networking** → **Generate Domain**
3. (Optioneel) Persistente data: Data blijft standaard niet bewaard bij een nieuwe deploy, waardoor vissen en andere data verloren gaan. Om data tussen (re)deploys te behouden, ga je naar je project canvas, rechtermuisklik op het canvas → **New Volume** → selecteer je service → mount path `/data`
4. Open de vissenkom: Open de gegenereerde URL in je browser

* *Gratis tier beschikbaar (~500 uur/maand). Daarna ongeveer $5 per maand om continu te draaien.*


* *Niet geaffilieerd met Railway. Ik zocht een optie waarbij mensen binnen een paar klikken / minuten hun eigen vissenkom online hebben. Dit leek een goede optie. Suggesties of feedback? Altijd welkom!* 

## Configuratie (optioneel)

De applicatie werkt direct zonder configuratie. Wil je het display of de controller aanpassen? Kopieer dan `config.example.json` naar `config.json` en pas de waarden aan:

```bash
cp config.example.json config.json
```

Beschikbare opties:

| Optie | Beschrijving                                                                                                                                                                                                                                      | Standaard |
|-------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------|
| `theme` | Thema van de vissenkom. Opties: `null` (automatisch: `summer` in juli en augustus, `autumn` in oktober en november, `halloween` van 19 okt t/m 1 nov, `christmas` van 13 t/m 26 dec, `newyear` van 27 dec t/m 6 jan, de rest van het jaar `normal`), `normal`, `spring`, `summer`, `autumn`, `winter`, `tropical`, `arctic`, `halloween`, `christmas`, `newyear` | `null` |
| `showFooter` | Toon de footer in de controller | `true` |
| `footerLink` | URL waar de footer naartoe linkt | `https://github.com/rickvanderwolk/vissenkom` |
| `footerLinkText` | Tekst van de link in de footer | `View on GitHub` |
| `showBehaviorEmoji` | Toon emoji's bij vissen die hun huidige gedrag weergeven (bijv. dansen, rusten, schooling) | `true` |
| `showControllerStatusBlocks` | Toon statusblokken in de controller (temperatuur, pomp, etc.) | `false` |
| `showAddFishTip` | Toon de tip-badge bovenin de controller die naar de "Vis toevoegen"-sectie linkt | `true` |
| `fishSpecies` | Geef elke vis een eigen soort (vorm, staart, vinnen en patroon), afgeleid uit naam en kleur. Uit = alle vissen hebben het klassieke uiterlijk | `false` |
| `uiStyle` | Uiterlijk van de kom als geheel. `classic`: kaartjes met naam, gezondheidsbalk en leeftijd bij elke vis, de balk bovenaan, het QR-blok links en alle lijstjes. `minimal`: naam met drie gezondheidsstipjes en daaronder de leeftijd, als losse tekst vlak boven de vis (bij honger of ziekte kleurt de naam geel of rood); geen balk en geen lijstjes; de QR-code op een houten bordje in de kom met daarop ook of je kunt voeren; temperatuur en water alleen bij een probleem. Rustiger bij veel vissen | `classic` |
| `showPanels` | Lijstjes links per stuk aan- of uitzetten, los van `uiStyle`: `newest` (nieuwste bewoners), `stars` (sterren van de kom), `legends` (legenden van de kom), `memorial` (in onze harten), `activity` (laatste activiteiten) en `version`. Wat je weglaat volgt de stijl: aan in `classic`, uit in `minimal`. Bijvoorbeeld `{ "activity": true }` om in `minimal` de activiteiten te tonen. "Legenden" verschijnt alleen als er een overleden vis bij de oudste drie hoort, "In onze harten" alleen als er een vis is overleden | volgt `uiStyle` |
| `quality` | Tekenkwaliteit van het display. `auto`: het display kiest zelf een niveau op basis van de gemeten framerate en past dat aan als het zwaarder of lichter wordt. `verylow`, `low`, `medium` of `high`: blijf op dat niveau (handig op een vast scherm, bijvoorbeeld een Raspberry Pi). De twee laagste niveaus laten de blur achter de lijstjes weg en beperken het canvas tot 1280 (`verylow`) of 1920 (`low`) pixels breed | `auto` |
| `hungerRate` | Gezondheidsverlies per 10 minuten door honger | `0.167` (~4 dagen tot dood) |
| `diseaseRate` | Extra gezondheidsverlies per 10 minuten bij ziekte zonder medicijnen | `0.083` |
| `viewport` | Object met `offsetTop`, `offsetBottom`, `offsetLeft`, `offsetRight` om het zichtbare gebied aan te passen (handig voor schermen met randen) | `0` voor alle waarden |

### Display beveiligen (optioneel)

Standaard kan iedereen die de URL opent het display zijn, zolang er nog geen display verbonden is. Wil je dat niet (bijvoorbeeld op een publiek domein), zet dan de omgevingsvariabele `DISPLAY_KEY` op een zelfgekozen geheime waarde en open de vissenkom met die waarde in de URL:

```
DISPLAY_KEY=mijn-geheim npm start
```

```
http://localhost:3000/?key=mijn-geheim
```

Op Railway zet je `DISPLAY_KEY` bij je service onder **Variables**. Zonder `DISPLAY_KEY` werkt alles zoals altijd.

## Credits

Geluidseffecten:
- Bell notification sound via [Pixabay](https://pixabay.com/sound-effects/bell-notification-337658/)
