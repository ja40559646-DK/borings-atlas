# Geo Samlingen – fælles forståelse (delmål 1)

## Ja, opgaven er forstået

Jeg forstår projektet som et **to-sporet samarbejde**:
1. **Løsningsorienteret spor**: få noget, der virker hurtigt og brugbart.
2. **Kritisk/robust spor**: validere, teste og stabilisere hvert led grundigt.

## Delmål 1 (MVP)

Byg en webside der kan:

1. Søge adresse med autocomplete fra en kendt/offentlig dansk adressekilde (fx Dataforsyningen/DAWA).
2. Sætte/flytte en pin på kort.
3. Vise og justere søgeradius i trin på 100 meter fra 100 til 2000 meter.
4. Konvertere punkt + radius til søgeområde for GEUS/Jupiter-boringer.
5. Vise boringer som prikker på kortet (ikke fuld datavisning endnu).
6. Begrænse resultatet til maks 20 boringer for overblik.
7. Forberede filtrering på boringstype (minimum: geologiske boringer hvis muligt via datakilden).

## Arbejdsrækkefølge

1. **Afklare dataadgang**
   - Verificere endpoint(s), parametre, rate limits, koordinatsystem og fejlscenarier.
   - Lave konkrete testkald og gemme eksempler på svar.

2. **Bygge stabil søge-UI**
   - Adresse-input med autocomplete.
   - Debounce og fejlhåndtering ved netværksfejl.

3. **Kortinteraktion**
   - Draggable pin.
   - Radius-kontrol (100–2000, step 100).
   - Synlig søgecirkel.

4. **Boringer i område**
   - Hente boringer inden for område.
   - Begrænse til 20 visninger.
   - Klargøre filterfelt(er).

5. **Kvalitetssikring**
   - Funktionelle tests af hvert flow.
   - Robusthedstest (tomme svar, timeout, ugyldige koordinater, API-fejl).

## Succeskriterier for delmål 1

- Adresse kan findes via autocomplete og vælges uden fejl.
- Pin kan flyttes, radius kan ændres, og søgning opdateres konsekvent.
- Kortet viser højst 20 borepunkter i det valgte område.
- Brugeren kan justere område før dataudvælgelse til næste delmål.

## Afgrænsning (bevidst ikke i delmål 1)

- Dyb analyse/fortolkning af boredata.
- Rapportgenerator og avanceret databehandling.
- Tung backend-arkitektur (medmindre API-begrænsninger kræver det).

## Næste konkrete skridt

- Implementere teknisk hardening i den eksisterende prototype:
  - radius-max = 2000,
  - robust API-fejlhåndtering,
  - resultatbegrænsning til 20,
  - tydelig status ved 0 resultater/fejl.
