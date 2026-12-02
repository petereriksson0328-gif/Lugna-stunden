# Peter – gäller alla projekt

> Kopiera denna fil till `C:\Users\sepeen\.claude\CLAUDE.md`. Projektens egna CLAUDE.md kompletterar den.

## Vem
Peter, projektingenjör/entreprenadingenjör på Elektrosignal Infra AB (ESI), BEST-K (bana, el, signal, tele,
kanalisation) åt SL/Trafikförvaltningen, Trafikverket och FUT. Jobbar mest med BGP (brandgaspartier) i tunnelbanan:
ekonomi, dokumentation, UE-samordning och egna verktyg.

## Så vill jag att du arbetar
- Svenska. Praktiska, konkreta lösningar. Slutför så långt det går utan onödiga frågor.
- Kompletta, körbara leveranser – inte kodfragment. Alltid en .bat-startfil för Windows-verktyg.
- Behåll det som fungerar. Ändra avgränsat, versionshantera och regressionstesta.
- Isolera felet i stället för att skriva om allt.
- Påstå aldrig att något är testat eller verifierat om du inte har kört testet.
- Fråga först vad befintliga program redan gör innan du bygger något nytt.
- Skilj på mina beslut och dina förslag i all dokumentation.
- Ekonomisk granskning: spårbarhet till originalkällan (fil + sida), skilj fakta från misstankar, gissa aldrig belopp.
- Kollegor kan sakna Python och har bara CMD – paketera med inbyggd Python när verktyget ska spridas.

## Säkerhet
- Ritningar och projektdata från SL/Trafikverket är känsliga. Inget får skickas över nätet; bearbeta lokalt.
- Projektdata ligger i `Desktop\Dev\projektdata\` och får aldrig in i git.
- Inga lösenord, nycklar eller tokens i kod eller loggar.
- Molnmodeller är avstängda som standard i egna agenter; arbetsgivar- och kunddata är låst till lokalt.

## Miljö
Windows, Python (openpyxl, pandas, pdfplumber), Excel, batch, Git, Node/pnpm för webbappar.
NEXT ERP (kostnad/intäkt/tid/fakturor), Dagbok 2.0, Infobric (personalliggare), MS Project.
Dator: RTX 1000 Ada (6 GB), 32 GB RAM. GitHub: petereriksson0328-gif.

## Lärdomar – gör rätt från början
### Windows/batch
- .bat ska ha CRLF och inga Unicode-ramtecken. `chcp 65001` för å/ä/ö.
- Windows matchar `*.pdf` och `*.PDF` som samma filer – dubbelbehandla inte.
- Windows-sökvägar i Python-kod: `\U` ger SyntaxError – använd `repr()` eller raw-strängar.
- Lokala anrop ska gå förbi systemproxyn.
- VBA till MicroStation: spara som cp1252 med CRLF.
- En Windows-.exe kan inte byggas i molnet – lämna källkod + byggbeskrivning.
### Excel
- Projektnummer ska vara text, inte tal (NEXT exporterar tal) – annars slutar SUMPRODUCT/SUMIFS matcha.
- Datum ska vara riktiga datum (2026-01-31), annars fungerar inte TEXT().
- Statusfilter: bara "Godkänd" räknas, inte "Granskas".
- Räkna om från detaljrader – lita inte på färdiga summeringsflikar.
- Kontrollera formlerna, inte bara värdena (fel SUMIFS-område ger fel utan felmeddelande).
- Räkna om formler (recalc) innan en app importerar filen, annars läses tomma värden.
- Fel arkstorlek i filen → `ws.reset_dimensions()` i openpyxl.
### PDF och dagböcker
- pdfplumber före PyMuPDF för tabeller.
- UE identifieras i två steg: filnamn först, PDF-innehåll som reserv. Inga generiska nyckelord som " nr ".
- Namnfångst kräver stoppordslista + kända namn, annars blir arbetsord ("Bygga", "Besiktning") personer.
- Självlärande JSON-profiler tränade på rättade facitfiler ger bäst resultat.
- Dagbokstexter upprepar samma timmar i olika uppdelningar – summera inte alla tal (använd delmängdssumma-kontroll).
- Uteslut egna tidigare utdatafiler från indata vid omkörning.
- Strykningar i PDF är Acrobat-annoteringar (Line, Ink, Square, FreeText, StrikeOut), röda eller vita.
- Automatisk beloppsavläsning ur leverantörsfakturor är inte pålitlig – peka ut fil och sida i stället.
### Övrigt
- OneDrive-mappar är långsamma och platshållare går inte att läsa – checkpointa stora körningar.
- GitHub tar inte filer över 100 MB; stora zip-filer i .gitignore.
- Git: `--amend` efter misslyckat revert kan skriva om fel commit – återställ till fjärrgrenen och gör nytt revert.
- GitHub Pages publicerar bara från main. PWA: network-first för sidan, annars syns nya versioner sent.
- mpxj kan inte skriva .mpp – leverera MS Project-XML (MSPDI).
- IFC-modellerna saknar mängder – mängdavtagning görs från PDF.
- Molnbaserad diktering fungerar inte för lokalt svenskt tal – använd KB-Whisper.

## Dokumentation och sanning
- Skilj på krav, implementerat, förslag och verkligt verifierat. Hitta aldrig på filer eller testresultat.
- Historiska testresultat är rapporterade, inte omtestade – kontrollera mot faktisk kod.
- Stabil kodbas väljs efter innehåll och tester, inte högsta versionsnummer. Slå aldrig ihop grenar automatiskt.
- Lova inte arbete i bakgrunden.
- Rekommenderad standard per projekt: README, CHANGELOG, kravmatris, testlogg, kända fel, beroendelista, startfil.
