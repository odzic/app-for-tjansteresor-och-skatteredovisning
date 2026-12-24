# app-for-tjansteresor-och-skatteredovisning

Webbapp för körjournal i företagsbil. Hela mappen läggs på en https-adress. Inget bygge och ingen server behövs.

- Positionen läses bara vid Starta resa, Stoppa resa och Hämta adress igen.
- Koordinaterna skickas till OpenStreetMaps tjänst Nominatim, som svarar med adressen.
- Sparade platser känns igen via positionen (150 m som standard) och fyller i namn, adress, besök och typen Tjänst. Då skickas ingen position till Nominatim.
- Journalen sparas bara i webbläsaren. Ladda ner en säkerhetskopia regelbundet.
- Rättelser och makuleringar loggas, men journalen är inte skyddad mot avsiktlig manipulation.

## Test

Kräver Playwright med Chromium: `node tests/app.test.js`. Position och adressvar är simulerade.
