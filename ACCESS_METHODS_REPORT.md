# GEUS/Jupiter adgangstest – 4 metoder

Formål: validere "indgangen" før videre udvikling.

## Kørte metoder (fra terminalmiljø)

1. WFS 1.1 + BBOX + GeoJSON (`OUTPUTFORMAT=application/json`)
2. WFS 1.1 + BBOX + standardformat (uden `OUTPUTFORMAT`)
3. WFS 2.0 + BBOX + GeoJSON (`COUNT=20`)
4. DAWA adresse-autocomplete (kontrolkald til Dataforsyningen)

## Resultat i dette container-miljø

Alle 4 metoder fejlede med netværksfejl:
- `curl: (56) CONNECT tunnel failed, response 403`

Det betyder, at dette miljø ikke kan nå de eksterne API'er via den aktuelle netværksvej/proxy.

## Konklusion

- Vi **dropper ikke projektet**.
- Vi har i stedet lavet robust fallback direkte i `index`, så appen prøver 4 Jupiter-metoder automatisk og viser tydeligt, hvilken metode der lykkes/mislykkes i den rigtige browser/driftskontekst.
- Næste beslutning afhænger af test i dit netværk/browser:
  - Hvis mindst én metode virker: vi fortsætter.
  - Hvis alle fejler: vi skal have afklaret netværksadgang/CORS/proxy og evt. lægge et lille backend-proxyled ind.
