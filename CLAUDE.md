# Lugna Stunden

> Repo: petereriksson0328-gif/Lugna-stunden (GitHub Pages). Global profil: `C:\Users\sepeen\.claude\CLAUDE.md`.
> Senast uppdaterad 2026-12-02 från sammanfattning av arbetet 2026-11-18.

## Vad
PWA för barn (10–14 år) och förälder: lugnande övningar, lugna spel, musik och en privat dagbok, med en föräldravy
på en egen telefon.

- Riktig app: https://petereriksson0328-gif.github.io/Lugna-stunden/
- Testmiljö: https://petereriksson0328-gif.github.io/Lugna-stunden/test/ (egna data, testklocka, exempeldata)

## Filer
`index.html`, `sw.js` (VERSION `lugna-v15` – bumpa vid varje ändring), `manifest.json`, `icons/`,
`tests/analys.test.js` (27 testfall för textanalysen), `.github/workflows/pages.yml`, `README.md`, `CLAUDE_CODE_PROMPT.md`.
PR #1–#18 är ihopslagna. Publiceringskörning 23 lyckades.

## Funktioner
- Rollval (barn eller förälder) först, därefter välkomst.
- Lugna-knappen: andningstriangel in 4 s, håll 2 s, ut 6 s; frågan kommer efter 5 andetag. Användningen loggas.
- Lugna spel: kalejdoskop, memory, sandträdgård, Mjuka dumplingen (molnvarianten). Lugn musik och Spotify-länkar.
- Privat dagbok; barnet väljer att dela per inlägg.
- Två telefoner: barnet skickar själv en krypterad rapport (kopplingskod) som omfattar 60 dagar. Påminnelse efter 7 dagar.
  Föräldratelefonen har låsskärm.

## Beslut (Peter)
- Dagboken är privat och delas per inlägg.
- Alternativ A: barnet skickar rapporten själv. Ingen GitHub-synk, ingen automatisk synk.
- Inga texter om självskada i det barnet ser.
- Ändringar går till grenen `test` först, sedan till `main`.
- Godkända förslag: kryptering med kopplingskod, låsskärm på föräldratelefonen, molnvarianten av dumplingen.

## Fallgropar
- GitHub Pages publicerar bara från `main`. En push till `test` startar därför flödet på `main`.
- Använd network-first för sidan. Med stale-while-revalidate syntes nya versioner först efter två omladdningar.
- Test och riktig app delar domän: separata cachar och prefixet `ls_test_` i lagringen.
- Ikonerna måste ligga i `icons/` där manifestet pekar, annars installeras inte service workern.
- Textanalysens spärr ska bara reagera på uttryck för vilja eller avsikt – vardagsuttryck gav falsklarm.
- Kör `tests/analys.test.js` efter varje ändring i textanalysen.

## Öppet
- Är installationen och kopplingen mellan telefonerna klar? Osäkert.
- Valet "Gäller det idag eller igår?" erbjöds men beställdes inte.
