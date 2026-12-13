# MultiFX 04 · Skærm og fodkontakter

Komponentforslag til forsøg, 20261212. Priserne er viste enhedspriser med forskelligt momsgrundlag. Fragt og eventuel import er ikke medregnet.

## Skærm

| Model | Hvorfor prøve den? | Pris og data |
|---|---|---|
| Waveshare 8DP-CAPLCD, 23741 | Førstevalg til test direkte på en pc. HDMI til billede, USB til touch. 1280 × 800 i liggende format, maks. 400 cd/m², opgivet 4 W. | [69,99 USD](https://www.waveshare.com/8dp-caplcd.htm) · [specifikationer](https://www.waveshare.com/wiki/8DP-CAPLCD) · [måltegning](https://files.waveshare.com/wiki/8DP-CAPLCD/8DP-CAPLCD.pdf) |
| Waveshare 8-DSI-TOUCH-A, 30326 | Vælg denne til første forsøg, hvis vi allerede har en understøttet MIPI DSI-platform. 800 × 1280 i portræt, 400 cd/m². Rotér både billede og touch. | [54,99 USD](https://www.waveshare.com/8-DSI-TOUCH-A.htm) · [platforme og kabler](https://www.waveshare.com/wiki/8-DSI-TOUCH-A) · [måltegning](https://files.waveshare.com/wiki/8-DSI-TOUCH-A/8-DSI-TOUCH-A-Size.pdf) |

Begge har 8″ IPS, optisk limet glas og kapacitiv touch med op til ti samtidige berøringer afhængigt af platform. De har samme ydre glasmål på 194 × 119 mm. Print, monteringspunkter og kabelplads skal kontrolleres særskilt. I Fusion skal vi modellere vægtykkelse, stik med kabler og bøjeradius, før vi godkender kabinettet.

Standardglasset rækker kun over ca. 73 % af frontens bredde. Det aktive billede på HDMI-modulet fylder ca. 65 %. Første prototype kan have plan sort ramme rundt om modulet. Vil vi have helt ubrudt glas som på konceptbilledet, skal vi undersøge specialglas med sort kanttryk hos leverandøren. Test refleksioner ved ståhøjde, læsbarhed i skråt lys og touch ved kanterne, før vi vælger overflade. Antirefleksbehandling er ikke bekræftet.

## Fodkontakter

1. Brug én [GØRVA Momento](https://www.banzaimusic.com/Gorva-Momento-SPDT.html) som reference for en blød, momentant virkende pedalkontakt. Forhandleren oplyser 4,76 EUR inkl. 19 % moms og 30.000 mekaniske aktiveringer. Lysring og bred ståltop kræver separat løsning.
2. Prøv én styret Ø20 mm ståltop med returfjeder, eftergivelig trykstift og mekanisk stop i kabinettet. Prøv en opal lysleder med ydre Ø23 mm og RGB-lysdioder på et separat print. Målet er jævn glød uden synlige lyspunkter.
3. Brug [Omron B3F-5000](https://components.omron.com/us-en/datasheet_pdf/A070-E1.pdf) som intern signalkontakt i forsøget. Det er en 12 × 12 mm printkontakt med 1,27 N aktiveringskraft, nominelt 0,3 mm vandring til kontakt og mindst 10 millioner aktiveringer under databladets betingelser. [DigiKey](https://www.digikey.dk/en/products/detail/aratas-formerly-omron-components/B3F-5000/165234) viser 5,45 kr. inkl. moms for én. Det gælder alene printkontakten. Hverken print eller kontakt må bære trådet. Dimensionér stop og fjedre efter tolerancer og mål kraft og vandring på den samlede knap.

## Første mekaniske prøve

[Skabelon i 1:1](output/pdf/MultiFX-04-front-1til1.pdf) til A4 liggende ved 100 %. Kontrollinjen skal måle 100 mm. Forslaget bruger et kabinet på 265 × 170 mm og 55 mm mellem centrene.

- Fra øverste venstre hjørne ligger glassets øverste venstre hjørne ved (35,5 mm, 6 mm). Kontakternes centre ligger ved x = 22,5 / 77,5 / 132,5 / 187,5 / 242,5 mm og y = 148 mm.
- Der er 13 mm fra ståltoppens kant til glasset og 11,5 mm fra lysringens yderkant. Prøv med forhøjede knapper og en model af glaskanten. En flad tegning viser kun afstanden i planet.
- Prøv at ramme B, C og D med sko uden at se ned. Test dobbeltslag, skæve tryk, langt tryk og tap-tempo. Ved kontakt med glasset prøves 10 mm større kabinetdybde med tilsvarende flytning af fodrækken.
- Skærmens fem etiketter kan ikke stå direkte over alle fem kontakter med det valgte billedfelt. Vis A–E ved navnene på skærmen og match farverne med lysringene.
