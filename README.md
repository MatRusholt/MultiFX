# MultiFX til guitar og bas

## Koncept 04 · 20261212

[Komponentforslag og kilder](Komponenter-04.md) · [A4-skabelon i 1:1](output/pdf/MultiFX-04-front-1til1.pdf)

![MultiFX med sort glasfront, fem fodkontakter i stål og aktivt preset markeret i turkis](Koncept-04.png)

En 8″ kapacitiv touchskærm og fem programmerbare fodkontakter er hele betjeningen. Drejeknapperne er fjernet. Fronten kombinerer sort dækglas med grafitgråt, børstet aluminium og en smal, blank affasning. Fodkontakterne har brede toppe i rustfrit stål. Den aktive lysring følger farven på det valgte preset.

### Elektronik · EL-01 · Rev. A

[Redigerbar SVG](MultiFX-04-elektronik.svg) · [PDF til A3](output/pdf/MultiFX-04-elektronik.pdf) · [PNG](MultiFX-04-elektronik.png)

![Blokdiagram over lydvej, betjening og strømforsyning](MultiFX-04-elektronik.png)

Forslaget bruger en separat lydprocessor, en skærmcomputer og en mikrocontroller til de fem magnetiske fodkontakter. Skærmcomputeren overfører de valgte presets til lydprocessoren på forhånd. Ved et tryk sender mikrocontrolleren valget direkte til lydprocessoren. Når lydprocessoren bekræfter skiftet, opdaterer mikrocontrolleren lysringen, og skærmcomputeren viser det aktive preset.

Første forsøg bør måle forsinkelsen fra instrumentindgang til linjeudgang, mens skærmen tegner, samt støj ved forskellige lysstyrker. Afprøv én analog Hall-sensor med den faktiske magnet og ståltop. Mål hvileposition, fuldt tryk og variation ved skævt tryk, før tærsklerne vælges. Den mekaniske kontakt i komponentoversigten er en alternativ løsning.

Lydformat, busser og processorfordeling er forslag. Vælg først konkrete kredse og forsyninger, når vi kender krav til regnekraft, hukommelse, indgange og udgange.

### Betjening til afprøvning

- Tryk på en effekt for at åbne store skydere. Træk i en blok for at flytte den i signalkæden.
- Lås touch under spil. Fodkontakterne er stadig aktive, og deres funktioner står nederst på skærmen.
- Hold C inde for midlertidigt at bruge B og D til at skrue ned og op for mastervolumen. Slip C for at vende tilbage. Afprøv med to fødder, og sørg for, at et langt tryk ikke også skifter preset.

### Første mål til Fusion

Prøv 265 × 170 mm med 55 mm mellem fodkontakternes centre. Et 8″ panel i 16:10 har et aktivt område på ca. 172 × 108 mm. Illustrationen er ikke målfast. Kontrollér plads til skærmmodulets ramme og fladkabel, før dybden fastlægges. Test med sko på en model i fuld størrelse, så en skosnude ikke rammer glasset. Afprøv en lav beskyttelseskant mellem skærm og fodkontakter.

## Arkiv · Koncept 03 · 20261212

![MultiFX med stor touchskærm, fem drejeknapper og fem fodkontakter](Koncept-03.png)

Udgangspunktet er [Darkglass Anagram](https://www.darkglass.com/pages/anagram-manual) med større touchskærm og fem fodkontakter. Vi har beholdt de fem drejeknapper fra [koncept 02](Koncept-02.png).

Tryk på en effekt i signalkæden for at vælge den. De fem drejeknapper kan nu justere effektens parametre. Vis parameternavn og værdi øverst på skærmen under hver knap. Nederst viser skærmen den aktuelle funktion for hver fodkontakt. På skitsen vælger A, B og C mellem Clean, Grit og Lead. D slår delay til og fra, og E styrer tempoet med gentagne tryk.

### Foreløbige mål til Fusion

| Del | Første forslag |
|---|---|
| Kabinet | 265 × 190 mm i plan |
| Kapacitiv touchskærm | 8″ i 16:10, aktivt område ca. 172 × 108 mm |
| Fodkontakter A–E | 55 mm centerafstand, 22,5 mm fra hver side til yderste center |

Prøv først en skabelon i fuld størrelse med sko på. Kontrollér både pladsen mellem kontakterne og risikoen for at ramme glasset. Afprøv en lav beskyttelseskant og en funktion til at låse touch under spil. Vælg et konkret skærmmodul og kontrollér ydre mål, fladkabel og monteringspunkter i Fusion, før vi fastlægger printenes omrids i KiCad. Skitsen er ikke målfast.

## Arkiv · Koncept 01 · 20261212

![Skitse af pedal og bagpanel](Koncept-01.png)

**Idé**  
En kompakt pedal, hvor man kan skifte lyd med foden og justere de vigtigste parametre midt i en øver. Alle mål og funktioner her er forslag. Tegningen er frihåndsstil og kan ikke bruges som boreskabelon.

## Sådan kunne den bruges

Vælg en lyd med Select, og tryk for at åbne effektkæden. Master styrer det samlede niveau. De tre små drejeknapper styrer Drive, Blend og Tone i spillevisningen. Ved redigering viser skærmen, hvad hver knap styrer.

| Fodkontakt | Bas | Guitar |
|---|---|---|
| A | Ren med let kompression | Ren med rumklang |
| B | Blanding af ren bas og drive | Crunch |
| C | Mere drive og fremhævet mellemtone | Solo med delay |

Det første forsøg med lyd er at dele signalet efter kompressoren. Den ene vej forbliver ren, den anden går gennem drive og tonefilter. Blend samler dem igen. Afprøv med både dybe bastoner og guitarakkorder. Kontrollér niveau, forsinkelse og fase mellem signalvejene, så lyden ikke bliver tynd ved mellemstillinger.

## Fra skitse til prototype

1. **Vælg anvendelse.** Skal pedalen kunne gå direkte i et PA-anlæg fra første version? Det påvirker blandt andet behovet for balanceret udgang, forstærkermodel og højttalersimulering.
2. **Fusion.** Prøv et kabinet på 180 × 110 mm med 60 mm mellem fodkontakternes centre. Lav en 1:1-skabelon, og prøv den med sko. Kontrollér plads til skærm, stik, kabler, print og afstandsstykker med faktiske komponentmål.
3. **Lydprototype.** Afprøv de to signalveje på et udviklingskort. Mål støj, forsinkelse og processorbelastning med den ønskede effektkæde, før vi vælger endelig processor.
4. **KiCad.** Brug omridset fra Fusion til den første printplacering. Forslaget til de fire jackstik er instrumentindgang, L/mono, R og hovedtelefoner. Bagpanelet viser også USB-C og strøm. Afklar behovet for DI, MIDI, expression og effektloop, før placeringen fastlægges. Kontrollér printet i Fusion med en STEP-eksport fra KiCad.
