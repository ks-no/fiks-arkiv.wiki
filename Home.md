Welcome to the gi-arkiv-2.0 wiki!

## Dokumentasjon

For oppdatert dokumentasjon om Fiks-Arkiv og implementasjonsdetaljer for protokollen anbefaler vi å se på sidene for Fiks-Arkiv protokollen og Fiks-Protokoll på ks-no.github.no her:
https://ks-no.github.io/fiks-plattform/tjenester/fiksio/arkiv/

Der finner man f.eks. lenker til Github prosjekter som hører sammen med protokollen.

## Hovedobjektene i Fiks Arkiv
Datamodellen følger Noark 5.
Noark 5 er dokumentert her: [Noark 5-standarden](https://www.arkivverket.no/forvaltning-og-utvikling/noark-standarden/noark-5/noark5-standarden)

**Mappe** er det overordnede objektet for å samle saker i. Det er mulig å ha mapper i mapper.

**Saksmappe** er en spesialisering av mappe og er den som brukes i saksarkiver. Ved blanding av mapper og saksmapper må saksmappe være nederste nivå. Oftest vil det kun være saksmappe.

**Registrering** er det overordnede objektet for å samle et sett med dokumenter som hører sammen, eller for å angi en hendelse.

**Journalpost** er en spesialisering av registrering og brukes for hendelser som skal inn i journalen, en oversikt over all korrespondanse til og fra organisasjonen, samt interne notater og rapporter. Oftest vil det kun være journalposter registrert i saksmapper.

**Dokumentbeskrivelse** inneholder info om hoveddokument og vedlegg knyttet til registreringen/journalposten.

**Dokumentobjekt** inneholder info om "filer". En dokumentbeskrivelse kan ha mange dokumentobjekt: Utkast arkivert og versjonert, formatvarianter som formater for tekstbehandling og visning, sladdet versjon m.m.

## Øvrige hovedobjekter i Noark 5

Noarks datamodell er hierarkisk med fire nivåer over mappe. Disse inngår dels som referanser fra mappe/saksmappe i GeoIntegrasjon:

**Arkiv** er øverste nivå og samler alt som en organisasjon arkiverer.

**Arkivdel** er en del av arkivet som er ordnet på samme måte (f.eks. etter gårds- og bruksnummer, eller etter en arkivkode). Det kan også lages arkivdeler for en tidsperiode. Det er vanlig at det emne-/funksjonsordnede arkivet har ny arkivdel for hver kommunestyreperiode i kommunene eller hvert 5. år for andre. Arkivdel er referert fra (saks-)mappen for å angi hvilken arkivdel denne ligger i.

**Klassifikasjonssystem** angir hvordan sakene i en arkivdel er ordnet, f.eks. om det er et objektarkiv/seriearkiv med gårds- og bruksnummer, lønnsnummer, klientnummer e.a., eller om det er et emnearkiv/funksjonsordnet arkiv etter en fast arkivnøkkel.

**Klasse** er selve arkivkoden som i et eiendomsarkiv normalt er gårdsnummer/bruksnummer, evt. kommunenummer-gårdsnummer/bruksnummer. I et emne-/funksjonsordnet arkiv kan det være en kode som A40, 001 eller 2.5.13. En saksmappe vil normalt ha en primær klasse som inngår i hierarkiet, men kan også ha sekundære klasser. I GeoIntegrasjon brukes objektet klasse knyttet til (saks-)mappe som inneholder informasjon om både klassifikasjonssystemet og klassen. Mappen kan ha flere klasser. Den første er da den primære og er den som styrer ordningen inn i arkivdelen, men de øvrige er tilleggsinformasjon.

## Valgt infrastruktur

GeoIntegrasjon 2.0 baserer seg på asynkron meldingsutveksling. Dette vil si at avsender ikke kan forvente at det vil utføres en handling på bakgrunn av sendt melding med det samme, men at handlingen vil skje en gang i fremtiden.

Asynkron meldingsutveksling medfører at avsender må håndtere at sendte meldinger ikke nødvendigvis blir utført med en gang, men at man får svar på meldingen på et senere tidspunkt. Det vil være 4 mulige utfall av en melding:
- Svar som bekrefter at handlingen meldingen skulle utføre var vellykket
- Svar som inneholder en feilmelding
- Meldingens levetid utløper (TTL). Avsender må avgjøre om dette håndteres med re-sending eller på annen måte
- Du får svar som sier at meldingen er mottatt, men mangler bekreftelse på at handlingen ble utført. Gitt at mottaker har bekreftet å mottatt meldingen er ansvaret for handling nå overført til mottaker. 

![](https://ezzwuq.am.files.1drv.com/y4mWyYWe79WHYpmhLHSejZtLOgZq1lDBse8H4kuOjnLAln9j76KQ55KacJGaIWhAwcaBBv6m0xg-Fo4kqpr6GQFi2Vh17vZoqYVewDSE99DNJCtZ7eqzfGTex-a0I1VxmklYABdeA7Z8sjLjlq7C_yvYzsT9fOUUtNOkRSv7gt8iKl3459cR0F7qSeZAOoNdASyEm1lo1qbp007okgZ6j7ZMw)

GeoIntegrasjon 2.0 vil ha meldinger både for arkivering og spørring mot arkivet. For avsendersystem som ikke har behov for å sende all informasjon en komplett arkivmelding inneholder vil det utvikles forenklede klienter som fyller ut nødvendige felter for å skape en gyldig arkivmelding. 

Fiks IO er en kanal for sikker maskin-til-maskin integrasjon. Denne kanalen kan benyttes for å bygge prosesser på tvers av systemer og organisasjoner, for eksempel når et fagsystem skal arkivere et dokument i et arkivsystem eller spørre om informasjon som er lagret i et annet system. Dokumentasjon for hvordan du kommer i gang med FIKS IO finnes [her](https://ks-no.github.io/fiks-plattform/tjenester/fiksio/).


### GeoIntegrasjon 2.0 - eFormidling
Arkivmeldingene som sendes er standardisert for å kunne sendes mellom GeoIntegrasjon og eFormidling uten at det er nødvendig å mappe mellom forskjellige formater underveis. Dette gjør at en statlig virksomhet kan sende en arkivmelding via sitt integrasjonspunkt til en kommunal varsomhets GeoIntegrasjon2.0 mottak via FIKS IO som vist i modellen under

![](https://ezzzuq.am.files.1drv.com/y4mftMDZkavuac9m7cLYhGpkDvY3kO8GGvK5h6UqwOqsZJISefSeHwmHL4zSK1FGmv6KaBjcmsL0kJSU2lIg_WuuKRDiYEBHCviCX5-_NoKIHCIkn157Wc-UlmRlev5SHpSpadWxCMmHkQlpgM6dbCT2ZouHz1fy8Aps2GgIg2B-EMIZ0EANof58oJh3Jn0vFgwIBwBEPABUxEtB1qpcX7u6A)

## GI Arkiv prinsipper

![](https://lucid.app/publicSegments/view/da22b28b-e77b-4086-9b1d-a76c2fc595b8/image.png)

GI Arkiv bruker en meldingstjeneste som Fiks IO til å sende meldinger aynkront mellom to systemer. 

### Nettverk
Siden hver bruker av Fiks IO kopler opp til Fiks IO som står sentralt, vil det kun være nødvendig med åpning mot Fiks IO for alle som bruker GI Arkiv.

### Tilgangskontroll
Hvert system må autentisere seg for å få tilgang til en konto i Fiks IO. Hver konto kan velge hvilken andre kontoer den vil motta meldinger fra. Autentisering foregår med maskinporten og Fiks autentisering. se https://ks-no.github.io for mer detaljer. 

### Asynkrone meldinger
GI Arkiv vil ha asynkrone meldinger, detter betyr at meldingene kan komme fram en tilfeldig tid i framtida. En bør sette fornuftige Time to live verdier på meldinger. Hvis en søker etter data vil kanskje 10-30s være en fornuftig timeout, mens arkviering av f.eks en journalpost kan ta 3 dager. Hvis en setter Time to live høgt kan systemer gå ned og komme opp igjen før den utfører oppgaven. Fiks IO garanterer heller ikke at meldingen kommer fram eller at de kommer fram i den rekkefølgen de ble sendt, så klienten må da ha en egen sjekk på om det er komt svar og eventuelt prøve på nytt hvis det er fornuftig.

### Protokoll versjoner
Protokollen er versjonert, hvis du lurer på hvilken protokollversjon mottaker støtter kan en sjekke dette i FiksIO konto katalogen.

Link til Gjennomgang av ulike brukstilfeller. - Mal For brukstilfelle - Arne.[Brukstilfeller](https://github.com/ks-no/gi-arkiv-2.0/wiki/Brukstilfeller)

Meldingsprotokollen- med meldinger og klient bibliotek - Tor kjetil

Implementasjon av grensesnittet – bruk av klient bibliotek - Tor kjetil

Validator - godkjente system