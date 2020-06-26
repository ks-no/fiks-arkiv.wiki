Avklaringer
* klasse vs nasjonale identifikatorer
* vurdere enum på denne personidentifikatorType = "F"
* vurdere om f.eks. offentlighetsvurdertDato trengs
* bruk av UUID i referanser vs. "initialer", ref. administrativ enhet


Eksempel
```csharp
//Fagsystem definerer ønsket struktur
            ArkivmeldingForenkletInnkommende inng = new ArkivmeldingForenkletInnkommende();
            inng.sluttbrukerIdentifikator = "Fagsystemets brukerid";

            inng.referanseSaksmappe = new Saksmappe()
            {
                tittel ="Tittel mappe",
                 klasse = new List<Klasse>
                { 
                    new Klasse(){ 
                        klassifikasjonssystem = "GID", 
                        klasseID = "0822-1/23"
                       
                    },
                    new Klasse(){
                        klassifikasjonssystem = "Fødselsnummer",
                        klasseID = "19085830948",
                        tittel = "Hans Hansen"
                    },
                    new Klasse(){
                        klassifikasjonssystem = "KK",
                        klasseID = "L3",
                        tittel = "Byggesaksbehandling"
                    },
                },
                referanseEksternNøkkel = new EksternNøkkel
                {
                    fagsystem = "Fagsystem X",
                    nøkkel = "752f5e31-75e0-4359-bdcb-c612ba7a04eb"
                }
            };

            inng.nyInnkommendeJournalpost = new InnkommendeJournalpost
            {
                tittel = "Tittel journalpost",
                mottattDato = DateTime.Today,
                dokumentetsDato = DateTime.Today.AddDays(-2),
                offentlighetsvurdertDato = DateTime.Today,
            };

            inng.nyInnkommendeJournalpost.referanseEksternNøkkel = new EksternNøkkel
            {
                fagsystem = "Fagsystem X",
                nøkkel = "e4712424-883c-4068-9cb7-97ac679d7232"
            };

            inng.nyInnkommendeJournalpost.internMottaker = new List<KorrespondansepartIntern>
            {
                new KorrespondansepartIntern() {
                    administrativEnhet = "Oppmålingsetaten",
                    referanseAdministrativEnhet = "b631f24b-48fb-4b5c-838e-6a1f7d56fae2"
                }
            };

            inng.nyInnkommendeJournalpost.mottaker = new List<Korrespondansepart>
            {
                new Korrespondansepart() {
                    navn = "Test kommune",
                    enhetsidentifikator = new Enhetsidentifikator() {
                        organisasjonsnummer = "123456789"
                    },
                    postadresse = new EnkelAdresse() {
                        adresselinje1 = "Oppmålingsetaten",
                        adresselinje2 = "Rådhusgate 1",
                        postnr = "3801",
                        poststed = "Bø"
                    }
                }
            };


            inng.nyInnkommendeJournalpost.avsender = new List<Korrespondansepart>
            {
                new Korrespondansepart() {
                    navn = "Anita Avsender",
                    personid = new Personidentifikator() { personidentifikatorType = "F",  personidentifikatorNr = "12345678901"},
                    postadresse = new EnkelAdresse() {
                        adresselinje1 = "Gate 1",
                        postnr = "3801",
                        poststed = "Bø" }
                }
            };


            inng.nyInnkommendeJournalpost.hoveddokument = new ForenkletDokument
            {
                tittel = "Rekvisisjon av oppmålingsforretning",
                filnavn = "rekvisisjon.pdf"
            };

            inng.nyInnkommendeJournalpost.vedlegg = new List<ForenkletDokument>
            {
                new ForenkletDokument(){
                    tittel = "Vedlegg 1",
                    filnavn = "vedlegg.pdf"
                }
            };
```

```xml
<?xml version="1.0" encoding="utf-16"?>
<arkivmelding xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns="http://www.arkivverket.no/standarder/noark5/arkivmelding">
  <system>Fagsystem X</system>
  <meldingId>e4712424-883c-4068-9cb7-97ac679d7232</meldingId>
  <tidspunkt>2020-06-26T13:09:18.4912905+02:00</tidspunkt>
  <antallFiler>2</antallFiler>
  <mappe xsi:type="saksmappe">
    <tittel>Tittel mappe</tittel>
    <klasse>
      <klassifikasjonssystem>GID</klassifikasjonssystem>
      <klasseID>0822-1/23</klasseID>
    </klasse>
    <klasse>
      <klassifikasjonssystem>Fødselsnummer</klassifikasjonssystem>
      <klasseID>19085830948</klasseID>
      <tittel>Hans Hansen</tittel>
    </klasse>
    <klasse>
      <klassifikasjonssystem>KK</klassifikasjonssystem>
      <klasseID>L3</klasseID>
      <tittel>Byggesaksbehandling</tittel>
    </klasse>
    <registrering xsi:type="journalpost">
      <dokumentbeskrivelse>
        <dokumentstatus>F</dokumentstatus>
        <tittel>Rekvisisjon av oppmålingsforretning</tittel>
        <tilknyttetRegistreringSom>H</tilknyttetRegistreringSom>
        <dokumentobjekt>
          <referanseDokumentfil>rekvisisjon.pdf</referanseDokumentfil>
        </dokumentobjekt>
      </dokumentbeskrivelse>
      <dokumentbeskrivelse>
        <dokumentstatus>F</dokumentstatus>
        <tittel>Vedlegg 1</tittel>
        <tilknyttetRegistreringSom>V</tilknyttetRegistreringSom>
        <dokumentobjekt>
          <referanseDokumentfil>vedlegg.pdf</referanseDokumentfil>
        </dokumentobjekt>
      </dokumentbeskrivelse>
      <tittel>Tittel journalpost</tittel>
      <korrespondansepart>
        <korrespondanseparttype>EM</korrespondanseparttype>
        <korrespondansepartNavn>Test kommune</korrespondansepartNavn>
        <organisasjonsnummer>
          <organisasjonsnummer>123456789</organisasjonsnummer>
        </organisasjonsnummer>
        <postadresse>Oppmålingsetaten</postadresse>
        <postadresse>Rådhusgate 1</postadresse>
        <postnummer>3801</postnummer>
        <poststed>Bø</poststed>
      </korrespondansepart>
      <korrespondansepart>
        <korrespondanseparttype>EA</korrespondanseparttype>
        <korrespondansepartNavn>Anita Avsender</korrespondansepartNavn>
        <foedselsnummer>
          <foedselsnummer>12345678901</foedselsnummer>
        </foedselsnummer>
        <postadresse>Gate 1</postadresse>
        <postnummer>3801</postnummer>
        <poststed>Bø</poststed>
      </korrespondansepart>
      <korrespondansepart>
        <korrespondanseparttype>IM</korrespondanseparttype>
        <korrespondansepartNavn>Oppmålingsetaten</korrespondansepartNavn>
        <administrativEnhet>Oppmålingsetaten</administrativEnhet>
      </korrespondansepart>
      <journalposttype>I</journalposttype>
      <dokumentetsDato>2020-06-24</dokumentetsDato>
      <mottattDato>2020-06-26T00:00:00+02:00</mottattDato>
      <offentlighetsvurdertDato>2020-06-26</offentlighetsvurdertDato>
    </registrering>
  </mappe>
</arkivmelding>
```