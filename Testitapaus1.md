### Testitapaus ID  : Test0101

  * Testitapauksen suunnittelija: Luoja
  * Testitapauksen hyväksyjä: Testeri
  * Luontipvm : 26.03.2017

### Päivityshistoria

* versio 0.1 - 26.01.2001 - Big boy - testitapaus luotu

### Testitapauksen kuvaus

Varmistetaan opinnäytetyön tekstiversion avautuminen arviointi palvelussa.

### Lähde testille

Testi on suunniteltu [Pilvifeaturen](https://github.com/k9005/Ohjelmistosuunnittelu-ja-testaus/wiki/pilvifeature) vaatimuksen perusteella.

* Käyttäjä näkee linkin arvioitavaan opinnäytetyöhön sivulla, mikä avaa työn auki.

### Alkutilanne (Pre-state): 

* Opinnäytetyö on ladattu palvelimelle.
*Opinnäytetyö on muutettu oikeaan formaattiin.

### Testiaskeleet (Test Steps)


 
| Askel | Odotettu tulos  | 
|:-: | :-:|
|  1. Klikkaa opinnäytetyön avaus linkkiä  | Linkki toimii ja uusi sivu aukeaa | 
|  2. Opinnäytetyötä selataan | Opinnäytetyö näkyy sivulla | 
|  3. Opinnäytetyö on oikean tekijän tekemä | Oikea opinnäytetyö on avautunut | 
|  4. Kaikki muotoilut ja tekstit näkyvät samalla tavalla kuin alkuperäisessä versiossa | Data ei ole korruptoitunut | 
 
### Huomioitava testin aikana

* Eriselaimet on huomioitava.

### Testin lopputilanne (End-State)
Linkkiä on painettu ja jotain aukeaa tai ei aukea.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS: Linkki toimii ja opinnäytetyö näkyy kunnollisena versiona.
* FAIL: Linkki ei toimi tai opinnäytetyö on viallinen/väärä.