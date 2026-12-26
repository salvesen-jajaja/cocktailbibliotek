# Cocktailbibliotek – arbeidsregler for Claude

Appen er en statisk PWA på GitHub Pages (`index.html` + `store.js` + `sw.js`). Det finnes ingen server: appen skriver selv til `data/*.json` og `images/` gjennom GitHub Contents API, med en nøkkel brukeren har limt inn på hver enhet. Brukeren skriver norsk; svar på norsk.

## Før du endrer noe
- Kjør alltid `git pull` først. Appen committer direkte til `main` («App: oppdaterer …»), så repoet endrer seg mellom øktene.
- Hold commits små og push raskt, så appen ikke får konflikt. Appen henter nyeste fil før hver lagring, men en push fra deg midt i en endring i appen kan gi en ekstra runde.
- Be aldri brukeren om tilgangsnøkkelen og skriv den aldri inn noe sted.

## Dataformat
- `data/recipes.json`: objekt `{ "<id>": oppskrift }`. id er kebab-case av navnet (f.eks. `amaretto-sour`). Felter: `navn`, `familie`, `servering`, `glass`, `garnityr`, `porsjoner`, `metode` (norsk), `notat`, `kilde`, `tags`, `provd` (bool), `favoritt` (bool), `bilde` (`images/<fil>.jpg`), `fokus` (`{x0,y0,x1,y1}` andeler som rammer inn drinken i bildet), `ingredienser`: `[{navn, mengde, enhet, kat, merke?, valgfri}]`. Bruk metriske mål (ml, g, stk, dash). Se eksisterende oppskrifter for kategorier (`kat`).
- `data/pantry.json`: `have` (nøkler for ingredienser hjemme), `custom` (egne ingredienser `{navn,kat}`), `flasker` (barskap med `niva`, `cl`, `profil`, `vmp` …).
- `data/handleliste.json`: `items` med `butikk` (`taxfree`/`butikken`), `vmp` `{pris, cl, url, sjekket, utgatt}`.
- JSON skrives med `indent=1`, `ensure_ascii=False` og linjeskift på slutten.

## Bilder («rydd i bildene»)
Bilder brukeren legger til i appen havner som `images/app-*.jpg` uten `fokus`. Når brukeren ber om opprydding:
1. Se på hvert bilde som mangler `fokus` (eller har dårlig utsnitt).
2. Sett `fokus` til minste rektangel rundt glass, innhold, garnityr og stett (+3 % luft), som andeler fra øvre venstre hjørne.
3. Bilder over ~900 px på lengste side kan skaleres ned (JPEG kvalitet ~80).
4. Slett bilder i `images/` som ingen oppskrift peker på, men spør først.

Barskap-flasker kan få `profil` (`{kork, pts:[[y,w]…]}`) laget fra et bilde av flasken – samme metode som i den gamle Claude-versjonen.

## Endre appen
- `index.html` inneholder all CSS og app-logikk. `store.js` etterligner db-APIet fra Claude-artefakten (`db.collection/doc`, `onSnapshot`, `set`, `update`, `delete`, `assets.upload`).
- Øk `CACHE`-navnet i `sw.js` når skallet endres, så telefoner får ny versjon.
- Test mobilvisning (375 og 320 px bredde): ingen sidelengs scrolling.
