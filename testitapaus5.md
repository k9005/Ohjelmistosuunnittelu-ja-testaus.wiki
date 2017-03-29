### Testitapaus ID  : Test0105

  * Testitapauksen suunnittelija: Luoja
  * Testitapauksen hyväksyjä: Testeri
  * Luontipvm : 26.03.2017

### Päivityshistoria

* versio 0.1 - 26.01.2001 - Big boy - testitapaus luotu

### Testitapauksen kuvaus

Varmistetaan että ylläpitäjä voi poistaa palveluun lisättyjä opinnäytetöitä.

### Lähde testille

Testi on suunniteltu [/arviointimuokattavuusfeaturen](https://github.com/k9005/Ohjelmistosuunnittelu-ja-testaus/wiki/arviointimuokattavuusfeature) vaatimuksen perusteella.

* Opinnäytetyö poistuu palvelusta ylläpidon poistaessa sen.

### Alkutilanne (Pre-state): 

* Opinnäytetyö on lisätty palvelimelle.
* Opinnäytetyö on poistettu palvelimelta.


### Testiaskeleet (Test Steps)


| Askel | Odotettu tulos  | 
|:-: | :-:|
|  1. Ylläpitäjä kirjautuu palveluun.  | Ylläpito näkymä tulee | 
|  2. Ylläpitäjä navigoi opinnäytetyöhön, minkä haluaa poistaa | Ylläpitäjä löytää poistettavan työn | 
|  3. Ylläpitäjä poistaa opinnäytetyön. | Opinnäytetyö hävitetään palvelusta | 
|  4. Ylläpitäjä kirjautuu ulos ja kirjautuu käyttäjänä sisään | Näkymä muuttuu | 
|  5. Käyttäjä yrittää löytää työn palvelusta | Käyttäjä ei löydä opinnäytetyötä | 
 


 

 
### Huomioitava testin aikana

* 

### Testin lopputilanne (End-State)
Opinnäytetyö on lisätty ja poistettu palvelusta.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS: Poistetusta opinnäytetyöstä ei löydy enään mitään dataa.
* FAIL: Poistettu opinnäytetyö näkyy nimenä tai tiedostona jollain sivulla.