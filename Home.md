Welcome to the gi-arkiv-2.0 wiki!

## Hovedobjektene i GeoIntegrasjon Arkiv
Datamodellen følger Noark 5.
Noark 5 er dokumentert her: [Noark 5-standarden](https://www.arkivverket.no/forvaltning-og-utvikling/noark-standarden/noark-5/noark5-standarden)

**Mappe**
Mappe er det overordnede objektet for å samle saker i. Det er mulig å ha mapper i mapper.

**Saksmappe**
Saksmappe er en spesialisering av mappe og er den som brukes i saksarkiver. Ved blanding av mapper og saksmapper må saksmappe være nederste nivå. Oftest vil det kun være saksmappe.

**Registrering**
Registrering er det overordnede objektet for å samle et sett med dokumenter som hører sammen, eller for å angi en hendelse.

**Journalpost**
Journalpost er en spesialisering av registrering og brukes for hendelser som skal inn i journalen, en oversikt over all korrespondanse til og fra organisasjonen, samt interne notater og rapporter. Oftest vil det kun være journalposter registrert i saksmapper.

**Dokumentbeskrivelse**
Dokumentbeskrivelsen inneholder info om hoveddokument og vedlegg knyttet til registreringen/journalposten.

**Dokumentobjekt**
Dokumentobjekt inneholder info om "filer". En dokumentbeskrivelse kan ha mange dokumentobjekt: Utkast arkivert og versjonert, formatvarianter som formater for tekstbehandling og visning, sladdet versjon m.m.

## Valgt infrastruktur - Espen

Grunnleggende prinsipper for grensesnittet. FLYT, - Idar

Link til Gjennomgang av ulike brukstilfeller. - Mal For brukstilfelle - Arne.

Meldingsprotokollen- med meldinger og klient bibliotek - Tor kjetil

Implementasjon av grensesnittet – bruk av klient bibliotek - Tor kjetil

Validator - godkjente system