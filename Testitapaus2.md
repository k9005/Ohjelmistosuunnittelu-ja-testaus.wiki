### Testitapaus ID  : Test0102

  * Testitapauksen suunnittelija: Luoja
  * Testitapauksen hyväksyjä: Testeri
  * Luontipvm : 26.03.2017

### Päivityshistoria

* versio 0.1 - 26.01.2001 - Big boy - testitapaus luotu

### Testitapauksen kuvaus

Varmistetaan opinnäytetyön tekstiversion avautuminen arviointi palvelussa, ilman erillistä tekstinkäsittely ohjelmaa.

### Lähde testille

Testi on suunniteltu [Pilvifeaturen](https://github.com/k9005/Ohjelmistosuunnittelu-ja-testaus/wiki/pilvifeature) vaatimuksen perusteella.

* Avaamiseen ei tarvita tiedostonkäsittely ohjelmia.

### Alkutilanne (Pre-state): 

* Opinnäytetyö on ladattu palvelimelle.
* Opinnäytetyö on muutettu oikeaan formaattiin.

### Testiaskeleet (Test Steps)


| Askel | Odotettu tulos  | 
|:-: | :-:|
|  1. Klikkaa opinnäytetyön avaus linkkiä  | Linkki toimii ja uusi sivu aukeaa | 
|  2. Uusi sivu/välisivu aukeaa | Opinnäytetyö näkyy sivulla | 
|  3. Opinnäytetyö näkyy tulleella sivulla, selaimen tukemalla formaatilla | Selain ei ole pyytänyt mitään ohjelmaa | 
 


 
### Huomioitava testin aikana

* Eriselaimet on huomioitava.
* Kysyykö selain tiedostoa avatessa jotain.

### Testin lopputilanne (End-State)
Linkkiä on painettu ja jotain näkyy tai ei näy.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS: Linkki avautuu ilman erillistä ohjelmaa ja näyttää opinnäytetyön.
* FAIL: Linkki ei toimi tai se vaatii ulkoisen ohjelman sen avaamiseen.