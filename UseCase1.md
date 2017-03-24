## Henkilöiden lisääminen arviointi sivustolle

Ylläpitäjä lisää käyttäjiä ja lähettää tunnukset, jotta he voivat kirjautua sisälle.

## Kuva

![](https://raw.githubusercontent.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/master/images/Actor%20ja%20case.png)




###Laatija	Tekijä.

  * 10.3.2017 / Versio	1
  * Käyttäjä tunnusten jakaminen käyttäjille.
  * Tunnusten luonti.
	
### Käyttäjäroolit	

  * Opettaja	Oikeudet kaikkien arviointeihin.
  * Tilaaja	Oikeudet vain omaan arviointiin.
  * Oppilas	Oikeudet vain omaan arviointiin.

### Esitiedot/ehdot	

  * Ylläpito kirjautuu järjestelmään sisään. Ylläpito lähettää asiakkaan antamaan sähköpostiin tunnukset, jotka toimivat arviointi sivustolla ylläpidon antaman ajan verran.

### Käyttötapauksen kuvaus

  * 1	Ylläpito kirjautuu sisään.
  * 2	Ylläpito siirtyy lisää arvioija kohtaan, lisää sähköpostin, oikeudet ja tunnusten voimassaolo ajan.
  * 3	Järjestelmä lähettää sähköpostiin(toimii myös tunnuksena) salasanan ja linkin, mistä sivustolle voi kirjautua.
  * 4	
  * 5	

### Poikkeukset
 
   * P1	Ylläpito lisää virheellisen sähköpostin, järjestelmä ilmoittaa siitä ja tunnus mitätöidään välittömästi.
   * P2 Sähköpostiin tulleesta linkistä ei kirjauduta tietyn ajan sisällä, tunnukset vanhenevat. 


	
### Lopputulos	

Ylläpidolle lähetetään vahvistus, että käyttäjä on ottanut tunnuksensa käyttöön.
Muut vaatimukset 
v1 Tunnukset tulee ottaa käyttöön viikon sisällä asiakkaan lisäämisestä.
v2 Asiakkaalla tulee olla voimassa oleva sähköposti tunnusten lisäämistä varten.


### Käyttötiheys	

Käyttäjiä voi lisätä rajattomasti

### Muuta	

