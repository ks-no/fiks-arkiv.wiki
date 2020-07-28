## Tilgang

### Test
Fiks har et komplett testmiljø som er koplet til testmiljøer av andre løsninger. For å få tilgang til Fiks test må en sende en liten mail til **fiks@ks.no** med hva en skal bruke testmiljøet til og om dere har testbrukere i idporten eller trenger det.

En må også ha en maskinporten klient fra idporten. Oppskrift på det ligger her: https://ks-no.github.io/fiks-plattform/difiidportenklient/

### Prod
Avtaler må signeres for bruke av Fiks, avtaler ligger her: https://svarut.wordpress.com/fiks/avtalen/
Når avtaler er signert og tilgang til fiks er gitt, må en ha maskinporten klient for prod: https://ks-no.github.io/fiks-plattform/difiidportenklient/

## Fiks konfigurasjon
En må så konfigurere opp Fiks IO i fiks platformen. Gå til https://forvaltning.fiks.test.ks.no/ for test eller https://forvaltning.fiks.ks.no/ for prod.
Aktiver tjenesten Fiks IO og lag en konto for Fagsystem eller Arkivsystem.

Arkivsystem bør velge at de støtter Gi Arkiv protokollen. Da vil andre kunne finne systemet om de søker etter det.

## Utvikle integrasjon

KS har laget klienter for java og .net. Teknisk informasjon om hvordan en lager integrasjon finnes her:
https://ks-no.github.io/fiks-plattform/tjenester/fiksio/