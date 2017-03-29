### Testitapaus ID  : Test0104

  * Testitapauksen suunnittelija: Luoja
  * Testitapauksen hyväksyjä: Testeri
  * Luontipvm : 26.03.2017

### Päivityshistoria

* versio 0.1 - 26.01.2001 - Big boy - testitapaus luotu

### Testitapauksen kuvaus

Varmistetaan että palvelun ylläpitäjällä ja käyttäjällä on oikeanlaiset näkymät.

### Lähde testille

Testi on suunniteltu [Navifeaturen](https://github.com/k9005/Ohjelmistosuunnittelu-ja-testaus/wiki/Navifeature) vaatimuksen perusteella.

* Käyttäjällä ja ylläpitäjällä on erilaiset näkymät.

### Alkutilanne (Pre-state): 

* Sivun koodi on kirjoitettu virheittä.
* Sivusto on palvelimella, mistä siihen voi yhdistää.
* Ylläpitäjällä ja käyttäjällä on eri toiminnot sivustolla.

### Testiaskeleet (Test Steps)


| Askel | Odotettu tulos  | 
|:-: | :-:|
|  1. Kirjaudutaan sisään käyttäjänä.  | Käyttäjä saa oman näkymän | 
|  2. Kirjaudutaan samalla sisään ylläpitäjänä. | Ylläpitäjä saa oman näkymän | 
|  3. Vertaillaan näkymiä. | Näkymät ovat erillaisia | 
|  4. Siirrytään seuraavalla sivustolle ja vertaillaan näkymiä. | Käyttäjältä ei löydy ylläpitäjälle suunniteltuja asioita | 
|  5. Jatketaan kohtaa 4. kunnes kaikki näkymät on käyty läpi. | Käyttäjältä ei löydy ylläpitäjälle suunniteltuja asioita | 
 


 

 
### Huomioitava testin aikana

* Mahdolliset puutteet ja virheelliset näkymät kirjataan.

### Testin lopputilanne (End-State)
Kaikki sivut ja alasivut on vertailtu.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS: Kummankaan sivuston näkymässä ei näy sinne kuulumattomia asioita.
* FAIL: Jommassa kummassa tai molemmissa näkymissä on sinne kuulumatonta tekstiä tai toimintoja.