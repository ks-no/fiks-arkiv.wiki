# Brukerhistorier

## Mal for brukstilfelle

Overskrift

Tekstlig beskrivelse av brukstilfelle med eventuelle forutsettninger.

Detaljert beskrivelse av brukstilfelle

Link til eksempelkode

### Eksempel

Finn areal for rektangel

Beregner areal for et rektangel. Bruker angir lengde og bredde programmet finner areal og viser dette.

1) Bruker angir lengde
2) Bruker angir bredde
3) Programmet beregner areal som lengde multiplisert med bredde
4) programmet skriver resultatet

[Eksemplekode ](https://github.com/ks-no/gi-arkiv-2.0/wiki/Finn-areal-eksemplekode)


## 1) Isy WinMap oppmålingsdialog
Gjør ikke noe i fagsystemet

## 2) Visma fagsystem
Arkivdanning skjer når en korrespondanse eller journalnotat ferdigstilles i fagsystem. Arkivering knyttes til mappe på nivå1 (dossiermappe) og mappe på nivå 2 (saksmappe tilhørende dossiermappen). Oppdatering av arkiv skjer ved endring av tittel for mappe på nivå 1, ved endring av klasse for mappe på nivå 1 og nivå 2, og ved avslutning av mapper både for nivå 1 og nivå 2. 

Opprette ny journalpost eller registrering
1. Sjekke om mappe på nivå 1 eksisterer eller ikke. Mappe kan være ordinær mappe eller mappe med spesialiseringen Saksmappe. Melding gis tilbake.
2. Dersom mappe ikke eksisterer benyttes metadata for mappe for opprette mappe. 
3. Sjekke om mappe på nivå 2 (saksmappe) eksisterer eller ikke. Melding gis tilbake.
4. Dersom mappe nivå 2 ikke eksisterer benyttes metadata for spesialisering saksmappe for å opprette mappe nivå 2. ReferanseforelderMappe benyttes for knytning til mappe på nivå 1.
5. Journalpost/registrering arkiveres til tilknyttet saksmappe. Journalpost har med arkivstruktur-elementene "journalpost" og "korrespondansepart". Disse 2 elementene finnes ikke i en Registrering. Registrering benyttes til å arkivere journalnotat fra fagsystemet. Melding gis tilbake og lagres som status på arkivdanningen i fagsystemet. 

OppdaterMappe
OppdaterMappe Tittel skjer når tittel på mappe endres i fagsystemet.
 
OppdaterMappe Beskrivelse skjer når beskrivelse endres for mappe i fagsystemet. 
 
OppdaterMappe PrimaerKlasse skjer når klasse (fnr) endres for objektbasert klassifikasjonssystem. Klassen må knyttes til riktig mappe.

OppdaterMappe SekundaerKlasse skjer når klasse (sakstype) endres for funksjonsbasert klassifikasjonssystem. Klassen må knyttes til riktig mappe.

OppdaterMappe Saksdato skjer når dato for saken endres i fagsystemet.

OppdaterMappe Saksstatus skjer når saken avsluttes/ferdigstilles i fagsystemet.

OppdaterMappe Saksansvarlig skjer når saksbehandler/ansvarlig endres for saken i fagsystemet.
 
AvsluttMappe skjer når person avsluttes/passiviseres i fagsystemet. Vil gjelde for mappe nivå 1 (dossiermappe).

 




## 3) Husbanken oversendelse fra etat til kommune
Søknad mottatt i husbanken:

1:
Husbanken sjekker Fiks IO katalogen og finner arkiv som støtter protokollen i kommunen søknaden skal sendes til.
Husbanken lager InngåendeJournalPost på ny mappe og sender til kommunen.
Tittel=Startlån søknad(Ref=e4reke, SakId=e4reke)
korrespondansepart, avsender.navn: <navn på søker>, avsender.fødselsnr: <fnr på søker>
eksternId: ref=e4reke, saksreferanse= 9hs2ir, sakid=e4reke
Legger ved alle filer i søknaden, kun pdf filer.
Husbanken mottar kvittering fra kommunen arkiv om at journalpost/mappe er arkivert

2. 
Husbanken har mottatt ettersendte vedlegg:
Husbanken sjekker Fiks IO katalogen og finner arkiv som støtter protokollen i kommunen søknaden skal sendes til (eller bruker samme Fiks IO konto som søknaden ble sendt til).
Husbanken lager InngåendeJournalPost på eksisterende mappe og sender til kommunen.
Tittel=Startlån ettersendt vedlegg(Ref=e4reke, SakId=e4reke)
korrespondansepart,  avsender.navn: <navn på søker>, avsender.fødselsnr: <fnr på søker>
eksternId: ref=e4reke, saksreferanse= 9hs2ir, sakid=e4reke
Legger ved alle filer i søknaden, kun pdf filer.
Husbanken mottar kvittering fra kommunen arkiv om at journalpost/mappe er arkivert
Husbanken fatter vedtak i saken:
Husbanken sjekker Fiks IO katalogen og finner arkiv som støtter protokollen i kommunen søknaden skal sendes til. (eller bruker samme Fiks IO konto som søknaden ble sendt til)
Husbanken lager UtgåendeJournalPost på eksisterende mappe og sender til kommunen.
Tittel=Vedtak og vedtaksgrunnlag for vedtaket(Ref=e4reke, SakId=e4reke)
korrespondansepart, mottaker.navn: <navn på søker>, mottaker.fødselsnr: <fnr på søker>
eksternId: ref=e4reke, saksreferanse= 9hs2ir, sakid=e4reke
Legger ved alle filer i vedtak, kun pdf
Husbanken mottar kvittering fra kommunen arkiv om at journalpost/mappe er arkivert

3.
Husbanken lager internt notat:
Husbanken sjekker Fiks IO katalogen og finner arkiv som støtter protokollen i kommunen søknaden skal sendes til. (eller bruker samme Fiks IO konto som søknaden ble sendt til)
Husbanken lager Internt notat på eksisterende mappe og sender til kommunen.
Tittel=Internt notat ved innstilling(Ref=e4reke, SakId=e4reke)
eksternId: ref=e4reke, saksreferanse= 9hs2ir, sakid=e4reke
Legger ved alle filer i vedtak, kun pdf
Husbanken mottar kvittering fra kommunen arkiv om at journalpost/mappe er arkivert

## 4) Isy Proaktiv
Starter på denne måten: Etter tilsyn kan det være aktuelt å sende ut noen brev. Noen brukere vil alltid opprette ny sak. Andre vil søke i systemet etter saker på dette matrikkelnummeret med en spesiell klassering og arkivdel og bruke denne saken dersom den finnes. Hvis den ikke finnes opprettes ny sak.

Dersom alltid ny sak
1. Opprett ny sak NySaksmappe(mappe)
1. Legg til eventuelt matrikkelnummer NyMatrikkelnummer
1. Legg til eventuelt nytt bygningsnummer NyBygning
1. Opprett ny journalpost med NyJournalpost(Journalpost)
1. Opprett nytt dokument med NyDokument(dokument)

Dersom eksisterende sak kan brukes

1. Søker frem saker FinnSaksmapper(liste av søkekriterier) enten et matrikkelnummer eller et bygningsnummer
1. Hvis det ikke finnes en sak av rett type 
1. 1. Opprett ny sak NySaksmappe(mappe)
1. 1. Legg til eventuelt matrikkelnummer NyMatrikkelnummer
1. 1. Legg til eventuelt nytt bygningsnummer NyBygning
1. 1. Opprett ny journalpost med NyJournalpost(Journalpost)
1. 1. Opprett nytt dokument med NyDokument(dokument)
1. Hvis det finnes en sak av rett type 
1. 1. Opprett ny journalpost med NyJournalpost(Journalpost)
1. 1. Opprett nytt dokument med NyDokument(dokument)

[Eksempelkode](https://github.com/ks-no/gi-arkiv-2.0/blob/9400ff26097998a282c7627d997bcdf8d18b4f28/dotnet-source/ks.fiks.io.arkivintegrasjon.tests/UnitTestBrukerhistorie4ProAktiv.cs#L1-L167)

## 5) Arkivering fra Elements eByggesak
Dette er en toveisprosess for å synkronisere mellom eByggesak og en arkivkjerne. Brukstilfellet beskriver overføringen fra eByggesak til arkivkjernen.

1. Finnes det arkivsak for denne byggesaken i arkivkjernen?
1. Hvis nei: Lag arkivsak med referanse til eiendom og fagsak i eByggesak
1. Hvor hver ferdigstilt journalpost i eByggesak, arkiver denne i arkivkjernen
* Legges i arkivsaken funnet / laget over
* Referanse til journalposten i eByggesak
* Inkluder alle dokumenter fra journalposten i eByggesak
* Avskriv evt. inngående ved produksjon av utgående

[Eksempelkode](https://github.com/ks-no/gi-arkiv-2.0/blob/master/dotnet-source/ks.fiks.io.fagsystem.arkiv.sample/Brukerhistorie5ArkiverEbyggesak.cs)
[Enhetstest](https://github.com/ks-no/gi-arkiv-2.0/blob/master/dotnet-source/ks.fiks.io.arkivintegrasjon.tests/UnitTestBrukerhistorie5ArkiverEbyggesak.cs)

Prosessen inkluderer også oppdateringer av saksobjektet, men det er ikke beskrevet her.

## 6) KS svarinn Mottak

## 7) Knytte dokumenter på en sak i arkivet til en sak i fagsystemet
Starter på denne måten: Søker frem alle dokumenter fra arkiv som er knyttet til en sak. Velger dokumenter som skal knyttes til og hvilken type dokumenter det er snakk om. Søknad, kartskisse med mer.

1. Oppmålingsdialog sjekker Fiks IO katalogen for å finne konto meldinger skal sendes til
1. Oppmålingsdialog henter alle dokumenter for saken
1. For alle dokumenter sjekkes det om ekstern id er en id til et dokument som er blitt produsert i fagsystemet
1. Hvis dokumentet ikke er produsert i Oppmålingsdialog vises det i ei liste
1. 1. Bruker velger hvilke dokumenter som skal refereres fra fagsystemet og sier hva de er, f.eks søknad, kartskisse
1. 1. Oppmålingsdialog refererer disse dokumentene med type og ekstern nøkkel


[Eksempelkode](https://github.com/ks-no/gi-arkiv-2.0/blob/9400ff26097998a282c7627d997bcdf8d18b4f28/dotnet-source/ks.fiks.io.arkivintegrasjon.tests/UnitTestBrukerhistorie7Oppmalingsdialog.cs#L1-L76)

## 8) Ekspedering - Sende dokumenter produsert i fagsystem via SvarUt

## 9) Arkivere div dokumentasjon
Starter på denne måten: Bruker skanner eller laster opp ulike dokumenter til fagsystem. Kan være avtaler, dokumentasjon av landmåling eller signerte protokoller osv. Fagsystemet oppretter en journalpost type notat og legger disse dokumentene inn i journalposten

1. Bruker skanner eller laster opp dokumenter i fagsystemet og angir hvilke type dokumenter det er snakk om
1. Oppmålingsdialog lagrer alle dokument i eget arkiv med kategorisering av type dokument
1. Bruker angir at fagsystem skal arkivere i arkiv
1. Oppmålingsdialog sjekker Fiks IO katalogen for å finne konto meldinger skal sendes til
1. Oppmålingsdialog oppretter et nytt internt notat med de opplastede dokumentene


[Eksempelkode](https://github.com/ks-no/gi-arkiv-2.0/blob/9400ff26097998a282c7627d997bcdf8d18b4f28/dotnet-source/ks.fiks.io.arkivintegrasjon.tests/UnitTestBrukerhistorie9Oppmalingsdialog.cs#L1-L244)

## 10) Sjekke om saksnummer finnes i arkiv
Starter på denne måten: Et skasnummer skal registreres i fagsystemet. Det må valideres at dette nummeret finnes i arkivet

1. Oppmålingsdialog sjekker Fiks IO katalogen for å finne konto meldinger skal sendes til
1. Programmet søker etter saker gitt saksår og sakssekvensnummer
1. Dersom en sak blir funnet returneres sant. Hvis ikke returneres usant



[Eksempelkode](https://github.com/ks-no/gi-arkiv-2.0/blob/9400ff26097998a282c7627d997bcdf8d18b4f28/dotnet-source/ks.fiks.io.arkivintegrasjon.tests/UnitTestBrukerhistorie11Oppmalingsdialog.cs#L1-L67)

## 11) Hente frem et dokument fra arkiv

Starter på denne måten  Fagsystem har dokumentid til dokumenter som det har lagret til arkivet. Dersom bruker ønsker å se på dokumentet hentes det fra arkivet og vises til bruker. Avhengig av hva som er registrert i fagsystem hentes dokument med utgangspunkt i saksår, sakssekvensnummer og dokument tittel eller med utgangspunkt i systemid

1. Hent via systemid. 
1. 1. Henter dokument med metoden HentFil
1. 1. Dersom fil inneholder filreferanse last ned dokument fra url
1. Hent via saksår, sakssekvensnummer og dokument tittel
1. 1. Finn dokumenter for sak via FinnDokumenterGittSaksnoekkel
1. 1. Hent fil for dokumentet med Hent fil
1. 1. Dersom fil inneholder filreferanse last ned dokument fra url


[Eksempelkode](https://github.com/ks-no/gi-arkiv-2.0/blob/9400ff26097998a282c7627d997bcdf8d18b4f28/dotnet-source/ks.fiks.io.arkivintegrasjon.tests/UnitTestBrukerhistorie10Oppmalingsdialog.cs#L1-L75)


## 12) Hente frem et dokument fra arkiv

## 13) Hente frem et dokument fra arkiv

## 14) Hente restanseliste og liste under arbeid fra fagsystem
Utgår fra GI Arkiv. Kandidat for GI Sak.

## 15) Abonnere på endringer i mappe eller arkivdel
Fagsystem vil ha varsel når det kommer nye journalposter på mappe eller nye mapper på arkivdel.
F.eks om det er felles postmottak til arkivet.
Eller politisk vedtak på et saksfremlegg. 

## 16) Fagsystem vil erstatte en registrering
Dette må gjøres via tjeneste for å la eksisterende registrering utgå (arkiverte data kan ikke endres).

## 17) Ny Klasse

## 18) Endring av klasse

## 19) Integrasjon mot fagsystem hvor brukere ikke synkroniseres

## 20) Kvalitetssikring av saksbehandler/faginstans offentlighetsvurdering