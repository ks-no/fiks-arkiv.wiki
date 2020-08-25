Kommentarer:
* sluttbrukerIdentifikator håndtering ?  opprettetAv og arkivertAv

Eksempel
```csharp
            //Fagsystem definerer ønsket struktur
                 ArkivmeldingForenkletUtgaaende utg = new ArkivmeldingForenkletUtgaaende
            {
                sluttbrukerIdentifikator = "9hs2ir",
                nyUtgaaendeJournalpost = new UtgaaendeJournalpost()
            };

            utg.referanseSaksmappe = new Saksmappe()
            {
                referanseEksternNøkkel = new EksternNøkkel
                {
                    fagsystem = "Fagsystem X",
                    nøkkel = "e4reke"
                }
            };

            utg.nyUtgaaendeJournalpost.tittel = "Vedtak og vedtaksgrunnlag for vedtaket(Ref=e4reke, SakId=e4reke)";
            utg.nyUtgaaendeJournalpost.referanseEksternNøkkel = new EksternNøkkel
            {
                fagsystem = "SvarUt.forsendelseId",
                nøkkel = "BBBBBB-BBBB-CCCC-BBBB-BBBBBBBBB"
            };

            utg.nyUtgaaendeJournalpost.internAvsender = new List<KorrespondansepartIntern>
            {
                new KorrespondansepartIntern() {
                    saksbehandler = "Sigve Saksbehandler",
                    referanseSaksbehandler = "60577438-1f97-4c5f-b254-aa758c8786c4"
                }
            };

            utg.nyUtgaaendeJournalpost.mottaker = new List<Korrespondansepart>
            {
                new Korrespondansepart() {
                    navn = "Mons Mottaker",
                    personid = new Personidentifikator() { personidentifikatorType = "F",  personidentifikatorNr = "12345678901"},
                    postadresse = new EnkelAdresse() {
                        adresselinje1 = "Gate 1",
                        adresselinje2 = "Andre adresselinje",
                        adresselinje3 = "Tredje adresselinje",
                        postnr = "3801",
                        poststed = "Bø" },
                    forsendelsemåte = "SvarUt",
                    deresReferanse = "SvarUt.forsendelseId - BBBBBB-BBBB-CCCC-BBBB-BBBBBBBBBB"
                },
                new Korrespondansepart() {
                    navn = "Foretak Mottaker",
                    enhetsidentifikator = new Enhetsidentifikator() {
                        organisasjonsnummer = "123456789"
                    },
                    kontaktperson = "Kris Kontakt",
                    postadresse = new EnkelAdresse() {
                        adresselinje1 = "Forretningsgate 1",
                        postnr = "3801",
                        poststed = "Bø" },
                    forsendelsemåte = "SvarUt",
                    deresReferanse = "SvarUt.forsendelseId - AAAAAAA-AAAA-AAAA-AAAA-AAAAAAAAAAAA"
                }
            };

            utg.nyUtgaaendeJournalpost.hoveddokument = new ForenkletDokument
            {
                tittel = "Vedtak om startlån",
                filnavn = "vedtak.pdf"
            };

            utg.nyUtgaaendeJournalpost.vedlegg = new List<ForenkletDokument>
            {
                new ForenkletDokument
                {
                    tittel = "Vedlegg 1",
                    filnavn = "vedlegg.pdf"
                }
            };
```
Eksempel på utgåendejournalpost.xml
```xml

<?xml version="1.0" encoding="utf-16"?>
<arkivmelding xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns="http://www.arkivverket.no/standarder/noark5/arkivmelding">
  <system>SvarUt.forsendelseId</system>
  <meldingId>BBBBBB-BBBB-CCCC-BBBB-BBBBBBBBB</meldingId>
  <tidspunkt>2020-08-25T11:32:40.3079733+02:00</tidspunkt>
  <antallFiler>2</antallFiler>
  <mappe xsi:type="saksmappe">
    <referanseEksternNoekkel>
      <fagsystem>Fagsystem X</fagsystem>
      <noekkel>e4reke</noekkel>
    </referanseEksternNoekkel>
    <registrering xsi:type="journalpost">
      <opprettetAv>9hs2ir</opprettetAv>
      <arkivertAv>9hs2ir</arkivertAv>
      <dokumentbeskrivelse>
        <dokumentstatus>F</dokumentstatus>
        <tittel>Vedtak om startlån</tittel>
        <tilknyttetRegistreringSom>H</tilknyttetRegistreringSom>
        <dokumentobjekt>
          <referanseDokumentfil>vedtak.pdf</referanseDokumentfil>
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
      <tittel>Vedtak og vedtaksgrunnlag for vedtaket(Ref=e4reke, SakId=e4reke)</tittel>
      <korrespondansepart>
        <korrespondanseparttype>EM</korrespondanseparttype>
        <korrespondansepartNavn>Mons Mottaker</korrespondansepartNavn>
        <foedselsnummer>
          <foedselsnummer>12345678901</foedselsnummer>
        </foedselsnummer>
        <postadresse>Gate 1</postadresse>
        <postadresse>Andre adresselinje</postadresse>
        <postadresse>Tredje adresselinje</postadresse>
        <postnummer>3801</postnummer>
        <poststed>Bø</poststed>
        <deresReferanse>SvarUt.forsendelseId - BBBBBB-BBBB-CCCC-BBBB-BBBBBBBBBB</deresReferanse>
        <forsendelsesmaate>SvarUt</forsendelsesmaate>
      </korrespondansepart>
      <korrespondansepart>
        <korrespondanseparttype>EM</korrespondanseparttype>
        <korrespondansepartNavn>Foretak Mottaker</korrespondansepartNavn>
        <organisasjonsnummer>
          <organisasjonsnummer>123456789</organisasjonsnummer>
        </organisasjonsnummer>
        <postadresse>Forretningsgate 1</postadresse>
        <postnummer>3801</postnummer>
        <poststed>Bø</poststed>
        <kontaktperson>Kris Kontakt</kontaktperson>
        <deresReferanse>SvarUt.forsendelseId - AAAAAAA-AAAA-AAAA-AAAA-AAAAAAAAAAAA</deresReferanse>
        <forsendelsesmaate>SvarUt</forsendelsesmaate>
      </korrespondansepart>
      <korrespondansepart>
        <korrespondanseparttype>IA</korrespondanseparttype>
        <korrespondansepartNavn>Sigve Saksbehandler</korrespondansepartNavn>
        <saksbehandler>Sigve Saksbehandler</saksbehandler>
      </korrespondansepart>
      <referanseEksternNoekkel>
        <fagsystem>SvarUt.forsendelseId</fagsystem>
        <noekkel>BBBBBB-BBBB-CCCC-BBBB-BBBBBBBBB</noekkel>
      </referanseEksternNoekkel>
      <journalposttype>U</journalposttype>
    </registrering>
  </mappe>
</arkivmelding>
```