## Käyttäjien kirjautuminen palveluun

Käyttäjä kirjautuu sisään saamillaan tunnuksilla..

## Kuva

![](https://raw.githubusercontent.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/master/images/Actor%20ja%20case.png)




### Laatija	Tekijä.

  * 24.3.2017 / Versio	1
  * Kirjautuminen palveluun.

	
### Käyttäjäroolit	

  * Opettaja	Oikeudet kaikkien arviointeihin.
  * Tilaaja	Oikeudet vain omaan arviointiin.
  * Oppilas	Oikeudet vain omaan arviointiin.

### Esitiedot/ehdot	

  * Käyttäjä siirtyy arviointi sivustolle kirjautumis kohtaan.

### Käyttötapauksen kuvaus

  * 1	Käyttäjä kirjoittaa sähköpostinsa ja annetun salasanan.
  * 2	Käyttäjä painaa kirjautumispainiketta.
  * 3	Järjestelmä ilmoittaa kirjautumisen onnistumisesta tai epäonnistumisesta.


### Poikkeukset
 
   * P1	Käyttäjä kirjoittaa virheellisen tunnuksen tai salananan, järjestelmä ilmoittaa siitä.
   * P2 Käyttäjä kirjautuu sisään vanhentuneilla tunnuksilla, järjestelmä ilmoittaa siitä. 
   * P3 Ensimmäisen kirjautumisen jälkeen on mahdollista vaihtaa salasana.


	
### Lopputulos	

Ylläpito näkee milloin viimeksi asiakas on kirjautunut palveluun.
# Muut vaatimukset 
v1 Tunnukset tulee ottaa käyttöön viikon sisällä sähköpostin saapumisesta.



### Käyttötiheys	

Kirjautumisia voi tehdä loputtomasti aktiivisilla tunnuksilla.



