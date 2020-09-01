Avklaringspunkter
* Der en ønsker synkroniserte brukere mellom arkiv og fagsystem så må noe mer enn navn benyttes. Feks referanseSaksbehandler:systemid eller saksbehandlerInit - https://github.com/difi/move-messagetypes/issues/5
* Skjerming - se https://github.com/ks-no/gi-arkiv-2.0/wiki/Eksempel-forenklet:-Skjerming

Kommentarer:
* Ragnar Sturtzel Synkronisering av brukere: En mulighet er å basere seg på objektet kode der beskrivelsen er navnet, koden er ID-en. En systemID er neppe felles på tvers. Initialer er fra gammelt av brukt for å identifisere (også i Noark 3), lenge også brukt for å logge inn. Men nå er e-postadresser i ferd med å ta over som identifikator. Ikke lett dette, tema for referansegruppen?
* Ragnar Sturtzel eInnsyn krever at personnavn skal tagges. Hvis det er fødselsnummer på en korrespondansepart er det mulig å fange det opp. Men hva hvis det ikke er dette?
* Ragnar Sturtzel Hvordan adresseres personer og organisasjoner med utenlandske ID-er?

![](https://github.com/Arkitektum/fiks.io.fagsystem.arkiv.sample/blob/master/ks.fiks.io.fagsystem.arkiv.sample/doc/datamodellforenklet.png)

Det legges opp til et bibliotek på klientsiden som inneholder denne modellen og konverterer til den fulle arkivmeldingen før oversending til arkivet.

**Meldingsprotokoll for forenklet arkivering (no.geointegrasjon.arkiv.oppdatering.arkivmeldingforenklet.v1):**
* no.geointegrasjon.arkiv.oppdatering.arkivmeldingforenklet.innkommende.v1
* no.geointegrasjon.arkiv.oppdatering.arkivmeldingforenklet.utgaaende.v1
* no.geointegrasjon.arkiv.oppdatering.arkivmeldingforenklet.notat.v1
* no.geointegrasjon.arkiv.oppdatering.arkivmeldingforenklet.oppdatersaksmappe.v1
* no.geointegrasjon.arkiv.oppdatering.arkivmeldingforenklet.fordelesaksmappe.v1
* no.geointegrasjon.arkiv.oppdatering.arkivmeldingforenklet.avsluttemappe.v1
* no.geointegrasjon.arkiv.oppdatering.arkivmeldingforenklet.gjenaapnemappe.v1
* no.geointegrasjon.arkiv.oppdatering.arkivmeldingforenklet.oppdaterregistrering.v1
* no.geointegrasjon.arkiv.oppdatering.arkivmeldingforenklet.fordeleregistrering.v1
* no.geointegrasjon.arkiv.oppdatering.arkivmeldingforenklet.ekspedere.v1
* ....