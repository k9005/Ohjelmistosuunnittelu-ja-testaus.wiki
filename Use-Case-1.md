## Henkilöiden lisääminen arviointi sivustolle

Ylläpitäjä lisää käyttäjiä ja lähettää tunnukset, jotta he voivat kirjautua sisälle.

## Kuva

![](https://raw.githubusercontent.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/master/images/Actor%20ja%20case.png)




###Laatija	Tekijä.

  * 10.3.2017 / Versio	1
  * Käyttäjä tunnusten jakaminen käyttäjille.
  * Esim. Tunnusten luonti.
	
### Käyttäjäroolit	

  * Opettaja	Oikeudet kaikkien arviointeihin.
  * Tilaaja	Oikeudet vain omaan arviointiin.
  * Oppilas	Oikeudet vain omaan arviointiin.

### Esitiedot/ehdot	

  * Ylläpito kirjautuu järjestelmään sisään. Ylläpito lähettää asiakkaan antamaan sähköpostiin tunnukset, jotka toimivat arviointi sivustolla ylläpidon antaman ajan verran.

### Käyttötapauksen kuvaus

  * 1	Ylläpito kirjautuu sisään.Esim. Käsittelijä syöttää ja tallentaa asiakkaan uudet osoitetiedot järjestelmään.
  * 2	Ylläpito siirtyy lisää arvioija kohtaan, lisää sähköpostin, oikeudet ja tunnusten voimassaolo ajan.
  * 3	Esim.Järjestelmä hakee yleisrekisterijärjestelmästä (esim VTJ) asiakkaan osoitetiedot. Järjestelmä vertailee osoitetietoja.
(P1)
  * 4	Esim. Järjestelmä tallentaa hyväksytyt osoitetiedot kantaan ja ilmoittaa käyttäjälle tietojen tallennuksen onnistumisesta.
  * 5	

### Poikkeukset
 
   * P1	

Esim. P1 Järjestelmä ilmoittaa käyttäjälle, että tiedoissa on eroja. Järjestelmä näyttää käyttäjän syöttämät ja yleisrekisterijärjestelmästä saadut tiedot rinnakkain käsittelijän ruudulla.
HUOM! Poikkeukset numeroidaan ja kukin sijoitetaan omaan ”lokeroon” ”, jotta niihin voidaan viitata tekstikuvauksesta.(Esim. P1) 
Poikkeukseen kirjoitetaan vain poikkeus, ei tilannetta/käsittelysääntöä, joka johtaa poikkeukseen, ne on kirjoitettu tekstikuvaukseen tai tarvittaessa käsittelysääntöön. 

Oletusarvoisesti käyttötapauksen suoritus keskeytyy poikkeukseen. Jos ei, siitä on mainittava.

  * P2	
	
### Lopputulos	

Kuvataan mikä on käyttötapauksen lopputulos. Esim. Asiakkaan tietoja on päivitetty. Tiedot on tallennettu tietokantaan. Asiakkaalle on lähetetty vahvistus tietojen päivittämisestä.
Muut vaatimukset v1	Kuvataan mitä muita vaatimuksia käyttötapaukselle asetetaan toiminnallisten vaatimusten lisäksi.
Esim. Asiakastietojen haku perustietorekisteristä ei saa kestää yli 25sek.
v2	
v3	

### Käyttötiheys	Kuvataan, kuinka usein käyttötapausta suoritetaan..

Esim. Muutoksia tehdään n.100/päivässä

### Muuta	Kuvataan muita käyttötapaukseen liittyviä oleellisia tietoja, kuten avoimia asioita, viittauksia käytettäviin koodistoihin jne.

