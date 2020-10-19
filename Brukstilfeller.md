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


## 1)Isy WinMap oppmålingsdialog
Gjør ikke noe i fagsystemet

## 2)Visma fagsystem
Denne er komplisert

## 3)Husbanken oversendelse fra etat til kommune

## 4)Isy Proaktiv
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

## 5)Arkivering fra Elements eByggesak

## 6)KS svarinn Mottak

## 7)Knytte dokumenter på en sak i arkivet til en sak i fagsystemet
[Eksempelkode](https://github.com/ks-no/gi-arkiv-2.0/blob/9400ff26097998a282c7627d997bcdf8d18b4f28/dotnet-source/ks.fiks.io.arkivintegrasjon.tests/UnitTestBrukerhistorie7Oppmalingsdialog.cs#L1-L76)

## 8)Ekspedering - Sende dokumenter produsert i fagsystem via SvarUt

## 9)Arkivere div dokumentasjon
[Eksempelkode](https://github.com/ks-no/gi-arkiv-2.0/blob/9400ff26097998a282c7627d997bcdf8d18b4f28/dotnet-source/ks.fiks.io.arkivintegrasjon.tests/UnitTestBrukerhistorie9Oppmalingsdialog.cs#L1-L244)

## 10)Sjekke om saksnummer finnes i arkiv
[Eksempelkode](https://github.com/ks-no/gi-arkiv-2.0/blob/9400ff26097998a282c7627d997bcdf8d18b4f28/dotnet-source/ks.fiks.io.arkivintegrasjon.tests/UnitTestBrukerhistorie11Oppmalingsdialog.cs#L1-L67)

## 11)hente frem et dokument fra arkiv
[Eksempelkode](https://github.com/ks-no/gi-arkiv-2.0/blob/9400ff26097998a282c7627d997bcdf8d18b4f28/dotnet-source/ks.fiks.io.arkivintegrasjon.tests/UnitTestBrukerhistorie11Oppmalingsdialog.cs#L1-L67)
## 12)Hente frem et dokument fra arkiv

## 13)Hente frem et dokument fra arkiv

## 14)Hente restanseliste og liste under arbeid fra fagsystem
Bør utgå fra GI Arkiv og heller inngå i GI Sak

## 15)Abonere på endringer i mappe eller arkivdel

## 16)fagsystem vil erstatte en registrering

## 17)Ny Klasse

## 18)Endring av klasse

## 19)Integrasjon mot fagsystem hvor brukere ikke synkroniseres

## 20)Kvalitetssikring av saksbehandler/faginstans offentlighetsvurdering