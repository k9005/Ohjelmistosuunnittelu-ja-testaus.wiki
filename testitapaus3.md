### Testitapaus ID  : Test0103

  * Testitapauksen suunnittelija: Luoja
  * Testitapauksen hyväksyjä: Testeri
  * Luontipvm : 26.03.2017

### Päivityshistoria

* versio 0.1 - 26.01.2001 - Big boy - testitapaus luotu

### Testitapauksen kuvaus

Varmistetaan että palvelun kaikki linkit ja painikkeet toimivat.

### Lähde testille

Testi on suunniteltu [Navifeaturen](https://github.com/k9005/Ohjelmistosuunnittelu-ja-testaus/wiki/Navifeature) vaatimuksen perusteella.

* Jokainen linkki ja painike toimii niinkuin on tarkoitettu.

### Alkutilanne (Pre-state): 

* Sivun koodi on kirjoitettu virheittä.
* Sivusto on palvelimella, mistä siihen voi yhdistää.

### Testiaskeleet (Test Steps)

| Askel | Odotettu tulos  | 
|:-: | :-:|
|  1. Etusivun jokainen linkki ja näppäin käydään läpi  | Linkit ja näppäimet avautuvat tai tekevät oikean toiminnon | 
|  2. Seuraavan sivun jokainen linkki ja näppäin käydään läpi | Linkit ja näppäimet avautuvat tai tekevät oikean toiminnon | 
|  3. Jatketaan kohtaa 2. niin kauan kun kaikki sivut ovat läpi käyty | Ongelmia tai virheitä ei tullut | 

 
### Huomioitava testin aikana

* Mahdolliset puutteet ja virheelliset näkymät kirjataan.

### Testin lopputilanne (End-State)
Kaikki linkit ja näppäimet on käyty läpi.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS: Jokainen linkki ja näppäin tekee sille suunnitellun toiminnon.
* FAIL: Jokin linkki tai näppäin tekee virheellisen toiminnon.