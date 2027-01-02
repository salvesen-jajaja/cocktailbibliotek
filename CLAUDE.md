# Cocktailbibliotek – arbeidsregler for Claude

Appen er en statisk PWA på GitHub Pages (`index.html` + `store.js` + `sw.js`). Det finnes ingen server: appen skriver selv til `data/*.json` og `images/` gjennom GitHub Contents API, med en nøkkel brukeren har limt inn på hver enhet. Brukeren skriver norsk; svar på norsk.

## Før du endrer noe
- Kjør alltid `git pull` først. Appen committer direkte til `main` («App: oppdaterer …»), så repoet endrer seg mellom øktene.
- Hold commits små og push raskt, så appen ikke får konflikt. Appen henter nyeste fil før hver lagring, men en push fra deg midt i en endring i appen kan gi en ekstra runde.
- Be aldri brukeren om tilgangsnøkkelen og skriv den aldri inn noe sted.

## Dataformat
- `data/recipes.json`: objekt `{ "<id>": oppskrift }`. id er kebab-case av navnet (f.eks. `amaretto-sour`). Felter: `navn`, `familie`, `rot`, `teknikk`, `servering`, `glass`, `garnityr`, `porsjoner`, `metode` (norsk), `notat`, `kilde`, `tags`, `provd` (bool), `favoritt` (bool), `bilde` (`images/<fil>.jpg`), `fokus` (`{x0,y0,x1,y1}` andeler som rammer inn drinken i bildet), `ingredienser`: `[{navn, mengde, enhet, kat, merke?, valgfri}]`. Bruk metriske mål (ml, g, stk, dash). Se eksisterende oppskrifter for kategorier (`kat`).
- `data/pantry.json`: `have` (nøkler for ingredienser hjemme), `custom` (egne ingredienser `{navn,kat}`), `flasker` (barskap med `niva`, `cl`, `profil`, `vmp` …).
- `data/handleliste.json`: `items` med `butikk` (`taxfree`/`butikken`), `vmp` `{pris, cl, url, sjekket, utgatt}`.
- JSON skrives med `indent=1`, `ensure_ascii=False` og linjeskift på slutten.

## Navneregler (bestemt av Richard, des. 2026)
- Ingrediensnavn på norsk; faguttrykk på engelsk (Shaken, Stirred, Built, Long, On the rocks, Served up, Spirit-forward, Rich, mixing glass). Glass på engelsk (Coupe, Rocks, Martini, Copper mug).
- **Testet produkt står som ingrediens** (f.eks. «JC Silver», «Dry Curaçao»). Feltet `type` holder sprittypen («Tequila») – brukes til pantry og gruppering. Alternativer i `forslag`, skrevet «Cointreau / Triple Sec»; appen viser «eller …» i liten skrift under.
- Bare sprittype som ingrediens (uten produkt): ingen `forslag`; appen viser «I barskapet: …» under.
- Merkevarer som *er* ingrediensen beholdes (Aperol, Campari, Drambuie, Angostura).
- Ikke produsentnavn i oppskriften (Dry Curaçao, ikke Pierre Ferrand Dry Curaçao) – det hører til barskapet.
- Alle hjemmelagde siruper/sukkerlake har notis `1:1` eller `2:1` (rich = 2:1). Ferdigprodukter (lønnesirup, maraschinosirup) uten.
- Eggehvite skrives «Foamee / Eggehvite», 3 drp (ikke i Margaritaskum – sifon).
- Dråper = `drp`. Alle mengder i ml.
- Kort åpner på 1 drink; valg 0,5 · 1 · 2 · 4 · 6 (eller `porsjonsvalg` per oppskrift). `porsjoner` = hvor mange drinker mengdene gjelder. Hver mengde kan også skrives over i oppskriften, så skaleres resten (ønsket av Andreas 01.01.2027). Det krever at `mengde` er et tall. Tallene har ingen strek eller annet fast merke (Andreas syntes stiplet strek var stygt), bare markering mens man skriver.
- Komponenter av hel sitrus har `frukt: true` (ønsket av Andreas 01.01.2027): valget er «1 frukt» / «2 frukter», og `porsjoner` = hvor mange frukter mengdene gjelder. `gir` = ferdig mengde i ml. Ikke skriv mengden ferdig i `notater` også. Kortet åpner på mengdene slik de er lagt inn.
- Varianter av samme drink (f.eks. Daiquiri med ulik rom): egne kort med felles `variantgruppe`, `variant` (kort etikett, f.eks. «Aged Rum») og `variantnr`. Navn som Cocktail Codex: «Daiquiri (Aged Rum)».
- Flere bilder av samme oppskrift: `bilde` + `fokus` er hovedbildet, eldre bilder i `bilder: [{bilde, fokus}]`.
- Alkoholfrie alternativer har egen type (Almave Ámbar = «Alkoholfri tequila», ISH London Botanical Spirit = «Alkoholfri gin»), så de aldri teller som den vanlige spriten.
- Pantry: gamle navn slås sammen via `PANTRY_ALIAS` i index.html. Flasker i barskapet har `profil` målt fra produktbilde; to flasker av samme produkt = to oppføringer (åpnet/uåpnet).

## Logg over gangene en drink er laget
Når brukeren forteller Claude at en drink er laget (ofte med et bilde), legges det i feltet `logg` på oppskriften. Appen viser loggen nederst i oppskriften, nyeste først, men har ingen knapp for å legge til.
- `logg`: `[{dato, bilde?, fokus?, endring?, notat?}]`. `dato` er `ÅÅÅÅ-MM-DD` (dagen drinken ble laget; i dag hvis brukeren ikke sier noe annet).
- `endring`: hva som var annerledes enn oppskriften, kort («20 ml limejuice i stedet for 30»). `notat`: hva brukeren syntes. Bare det brukeren har sagt; utelat felt som mangler.
- Bildet lagres som `images/logg-<id>-<dato>.jpg` (maks ~900 px, kvalitet ~80, uten EXIF/GPS), med `fokus` som for andre bilder. Hovedbildet i `bilde` endres ikke, med mindre oppskriften mangler bilde eller brukeren ber om det.
- Selve oppskriften endres ikke av en logg. Sett `provd: true`.
- Repoet er offentlig: ikke skriv navn på gjester eller andre private ting i loggen uten at brukeren ber om det.

## Bilder («rydd i bildene»)
Bilder brukeren legger til i appen havner som `images/app-*.jpg` uten `fokus`. Når brukeren ber om opprydding:
1. Se på hvert bilde som mangler `fokus` (eller har dårlig utsnitt).
2. Sett `fokus` til minste rektangel rundt glass, innhold, garnityr og stett (+3 % luft), som andeler fra øvre venstre hjørne.
   Appen bruker `fokus` til å plassere drinken i buerammen i oversikten (`placeArch` i index.html): luft på sidene og under buen. Et presist `fokus` er vanligvis nok. Ber brukeren om finjustering av ett bilde i rammen, legg `ramme` på oppskriften: `{zoom, x, y}` (`zoom` 1.1 = 10 % større; `x`/`y` = andel av rammen mot høyre/ned, negativt = venstre/opp). Fjern `ramme` når hovedbildet byttes.
3. Bilder over ~900 px på lengste side kan skaleres ned (JPEG kvalitet ~80).
4. Slett bilder i `images/` som ingen oppskrift peker på, men spør først.

Barskap-flasker kan få `profil` (`{kork, pts:[[y,w]…]}`) laget fra et bilde av flasken – samme metode som i den gamle Claude-versjonen.

Drinker uten bilde får en illustrasjon som appen tegner fra oppskriften (`drinkArt` i index.html): vintage menytegning i én farge, med glass fra `glass`/`servering` og pynt fra `garnityr` (det første forslaget) og ingrediensene. Pynt skal sitte riktig: skiver og chili på kanten, twist som slank spiral liggende over kanten, urter og spyd nedi drinken. Isen flyter ikke: én stor isbit står på bunnen i Rocks, og isbitene er stablet fra bunnen i Highball. Blir en tegning feil, rett helst `glass` eller `garnityr` på oppskriften. Den forsvinner når drinken får `bilde`. Komponenter får råvaren selv, valgt ut fra navnet (`komponentArt` i index.html, motivene er valgt av Andreas 31.12.2026): hel sitron på skrå med to blader, en rundere lime med samme to blader, en hel kokosnøtt bak til venstre med en halv foran til høyre og smale, glatte blader uten nerver (plasseringen er etter en referanse fra Andreas), ellers en skumtopp uten glass med et limehjul som står nedi skummet. Lag et eget motiv når en ny komponent uten bilde ikke passer.

## Familie og teknikk (bestemt av Andreas 30.12.2026)
- Appen kan gruppere på begge: **Familie** (den finere inndelingen) og **Root 6**.
- `familie`: Margarita, Sour, Daiquiri, Gimlet, Smash, Fizz, Highball, Mule & Buck, Old Fashioned, Spirit-forward, Punch & Tiki, Cremet & dessert, Komponenter eller Infusjoner.
- `rot` er én av de seks rotdrinkene i Cocktail Codex (Death & Co.), og vises på kortet: `Old Fashioned` (sprit, litt sødme, bitter), `Martini` (sprit og vermut, gjerne bitters, også Manhattan og Negroni), `Daiquiri` (sprit, sitrus, sukker), `Sidecar` (sprit, sitrus, og likør som viktig del av sødmen, også margarita), `Highball` (hvilken som helst sprit og alkoholfri mixer), `Flip` (egg eller fløte gir fylden). Mangler `rot`, brukes `FAM_ROT` i index.html. Komponenter og infusjoner har ingen `rot`.
- Oppskriften viser et lite kart fra rotdrinken til drinken (`rotKart`): hva som fyller hver rolle (Sprit → Gin) og hva som er lagt til. Rollene er allmenne (Bitters, ikke Angostura; Sprit, ikke Whisky). Det regnes ut fra `rot` og ingrediensenes `kat`/`type`, så riktig `kat` er viktig på nye oppskrifter. Bestanddelene i rotdrinkene står i `ROT`, og vises også øverst i hver gruppe når man grupperer etter Root 6. Minst mulig tekst.
- Drinkvelgeren (`VELG`) utleder humør, smak, sprit og servering fra oppskriften. Nye drinker blir med av seg selv.
- `teknikk` skal alltid fylles ut på drinker: `Shaken`, `Stirred`, `Built` eller `Blended`. Skum og infusjoner laget i iSi-sifon har `Sifon`.
- `base` settes bare når spriten over navnet ellers blir feil (Amaretto Sour har `"base": "Amaretto"`).
- `tags` vises ikke i appen, bare i søk. Ikke gjenta familie, rot, teknikk eller sprit der.

## Kortene i oversikten (valgt av brukeren des. 2026)
Bilde til venstre. Over navnet: spriten (eller varianten). Under: «rot · teknikk» med ikon, og én linje om drinken kan lages. Samme system øverst i oppskriften. Ingenting skal stå to ganger: sier navnet familien, står bare teknikken under (`kortNavn`, `kortLinje`). Komponenter merkes ikke som «Komponent», verken i oversikten eller inne på kortet. Ingen ingrediensliste, og ingenting under bildet. Navnet får høyst to linjer, med linjeskift på et naturlig sted (`kortTittel`). Hold kortene like høye uansett drink.

## Del som bilde (ønsket av Andreas 02.01.2027)
Deleknappen i oppskriften deler et bilde (JPEG), ikke en lenke. `lagKort` i index.html tegner kortet på et lerret, alltid i lyse farger: bildet i buerammen (`placeArch`, ellers `drinkArt`), navn, teknikk/glass/garnityr, mengdene slik de er skalert, og fremgangsmåten. Det skal være enkelt: ikke legg til pantry, notater, kilde, rotkart eller logo. Støttes ikke deling av filer, lastes bildet ned.

## Endre appen
- Logoen (`icons/`, kilde `icons/logo.svg`) er tegningen av Gin Basil Gimlet i buerammen: kremfarget bue og messingramme på appens grønne. Små størrelser er uten skravering. Øk `?v=` på ikonlenkene i `index.html` og `manifest.webmanifest` når ikonene endres.
- `index.html` inneholder all CSS og app-logikk. `store.js` etterligner db-APIet fra Claude-artefakten (`db.collection/doc`, `onSnapshot`, `set`, `update`, `delete`, `assets.upload`).
- Øk `CACHE`-navnet i `sw.js` når skallet endres, så telefoner får ny versjon. Appen laster seg da selv på nytt neste gang den åpnes eller hentes frem (nederst i `index.html`). Skallet hentes alltid utenom nettleserens ti minutters mellomlager.
- Test mobilvisning (375 og 320 px bredde): ingen sidelengs scrolling.
- iPhone: linjer nederst i arket (`.deck`, `.velgfot`) har selv luft til hjemstreken; arket skal da ikke ha `padding-bottom`. Bunnmenyen skjules mens man skriver, og et felt med fokus skal ikke skjules før tastaturet er på vei ned (iOS 26-feil med faste elementer).
