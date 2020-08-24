Kommentarer:
* ekstern nøkkel på arkivmelding (Fikset)
* Med og uten oppfølging av notat?

Eksempel
```csharp
//Fagsystem definerer ønsket struktur
            ArkivmeldingForenkletNotat notat = new ArkivmeldingForenkletNotat
            {
                sluttbrukerIdentifikator = "9hs2ir",
                nyttNotat = new OrganinterntNotat()
               
            };

            notat.referanseSaksmappe = new Saksmappe()
            {
                referanseEksternNøkkel = new EksternNøkkel
                {
                    fagsystem = "Fagsystem X",
                    nøkkel = "e4reke"
                }
                ,
                klasse = new List<Klasse>
                {
                    new Klasse(){
                        klassifikasjonssystem = "Søknadsreferanse",
                        klasseID = "9hs2ir"

                    }
                },
            };

            notat.nyttNotat.tittel = "Internt notat ved innstilling(Ref=e4reke, SakId=e4reke)";
            notat.nyttNotat.referanseEksternNøkkel = new EksternNøkkel
            {
                fagsystem = "Fagsystem X",
                nøkkel = "e4reke"
            };

            notat.nyttNotat.internAvsender = new List<KorrespondansepartIntern>
            {
                new KorrespondansepartIntern() {
                    saksbehandler = "Ståle Låne",
                    referanseSaksbehandler = "325abaf3-f607-4fe1-9413-91145db22d1f"
                }
            };
            
            notat.nyttNotat.internMottaker = new List<KorrespondansepartIntern>
            {
                new KorrespondansepartIntern() {
                    saksbehandler = "Sigve Saksbehandler",
                    referanseSaksbehandler = "60577438-1f97-4c5f-b254-aa758c8786c4"
                }
            };


            notat.nyttNotat.hoveddokument = new ForenkletDokument
            {
                tittel = "Internt notat ved innstilling",
                filnavn = "notat.pdf"
            };

           

            //Konverterer til arkivmelding xml
            var arkivmelding = Arkivintegrasjon.ConvertForenkletNotatToArkivmelding(notat);
            string payload = Arkivintegrasjon.Serialize(arkivmelding);
```
Eksempel på organinterntnotat.xml
```xml
<?xml version="1.0" encoding="utf-16"?>
<arkivmelding xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns="http://www.arkivverket.no/standarder/noark5/arkivmelding">
  <system>Fagsystem X</system>
  <meldingId>e4reke</meldingId>
  <tidspunkt>2020-08-24T13:47:41.5710282+02:00</tidspunkt>
  <antallFiler>1</antallFiler>
  <mappe xsi:type="saksmappe">
    <klasse>
      <klassifikasjonssystem>Søknadsreferanse</klassifikasjonssystem>
      <klasseID>9hs2ir</klasseID>
    </klasse>
    <referanseEksternNoekkel>
      <fagsystem>Fagsystem X</fagsystem>
      <noekkel>e4reke</noekkel>
    </referanseEksternNoekkel>
    <registrering xsi:type="journalpost">
      <dokumentbeskrivelse>
        <dokumentstatus>F</dokumentstatus>
        <tittel>Internt notat ved innstilling</tittel>
        <tilknyttetRegistreringSom>H</tilknyttetRegistreringSom>
        <dokumentobjekt>
          <referanseDokumentfil>notat.pdf</referanseDokumentfil>
        </dokumentobjekt>
      </dokumentbeskrivelse>
      <tittel>Internt notat ved innstilling(Ref=e4reke, SakId=e4reke)</tittel>
      <korrespondansepart>
        <korrespondanseparttype>IA</korrespondanseparttype>
        <korrespondansepartNavn>Ståle Låne</korrespondansepartNavn>
        <saksbehandler>Ståle Låne</saksbehandler>
      </korrespondansepart>
      <korrespondansepart>
        <korrespondanseparttype>IM</korrespondanseparttype>
        <korrespondansepartNavn>Sigve Saksbehandler</korrespondansepartNavn>
        <saksbehandler>Sigve Saksbehandler</saksbehandler>
      </korrespondansepart>
      <referanseEksternNoekkel>
        <fagsystem>Fagsystem X</fagsystem>
        <noekkel>e4reke</noekkel>
      </referanseEksternNoekkel>
      <journalposttype>I</journalposttype>
    </registrering>
  </mappe>
</arkivmelding>
```