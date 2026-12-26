# Cocktailbibliotek

Søkbart bibliotek over egne cocktailoppskrifter, med pantry, barskap og handleliste (Taxfree/Butikken med Vinmonopolet-priser).

**Åpne appen:** https://salvesen-jajaja.github.io/cocktailbibliotek/

## Legg den på hjemskjermen
- **iPhone:** åpne lenken i Safari → Del → «Legg til på Hjem-skjerm».
- **Android:** åpne i Chrome → ⋮ → «Installer app».
- **Mac:** Safari → Arkiv → «Legg til i Dock», eller Chrome → «Installer Cocktailbibliotek».

## Lagring og synk
All data ligger i dette repoet. Appen leser og skriver filene direkte gjennom GitHub, så det du endrer på telefonen dukker opp på Mac-en (og hos Claude) og omvendt.

For å kunne lagre trenger hver enhet en egen tilgangsnøkkel. Trykk **Synk** øverst i appen og følg stegene der. Nøkkelen skal kun ha tilgang til dette repoet (Contents: Read and write) og lagres bare på enheten.

| Fil | Innhold |
|---|---|
| `data/recipes.json` | Oppskriftene, nøkkel = id |
| `data/pantry.json` | Pantry og barskap (`have`, `custom`, `flasker`) |
| `data/handleliste.json` | Handlelisten (`items`) |
| `data/favoritter.json` | Favorittmerker i pantry |
| `images/` | Bilder |

Se `CLAUDE.md` for hvordan data skal redigeres.
