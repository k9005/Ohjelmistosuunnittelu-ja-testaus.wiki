# Vaatimusmäärittely


## Sisällysluettelo

* [Asiakastarina](Asiakastarina)
* [Sidosryhmät ja profiilikuvaukset]()
* [Sidosryhmäkuva]()
* [Asiakaspolku]()
* [Yleinen käyttötapaus]()
* [Yleiset toiminnalliset vaatimukset]()
* [Yleiset ei-toiminnalliset vaatimukset]()
* [Palvelu MockUp]()
* [Tärkeimmät ominaisuudet]()
* [Julkaisun suunnitelma]()
* [Palvelun/ohjelmiston arkkitehtuuri]()
* [Testaus ja laadunvarmistus]()
* [Lähteet]()

## Johdatus
Tässä vaatimusmäärittelyssä käydään läpi sähköistä vaihtoehtoa opinnäytetöiden arvioimiseen. Paperiarviointi on nykyään hyvin työläs ja vaikea kontrolloida koulutusvastaavan puolelta. Sähköinen palvelu tekee arvioimisesta helpompaa ja yksinkertaisempaa, sekä arviointien valvonta ja säilöminen on vaivatonta ja suoraviivaisempaa. 


### Palvelukuvaus
Palvelu on netissä toimiva itsenäinen sivusto, minne vastuuopettaja lisää arvioitavat opinnäytetyöt. Arvioijat kirjautuvat sivustolle ja arvioivat työt, joihin heillä on pääsy arviointiin. Tarkoitus on nopeuttaa ja helpottaa arviointi tapahtumaa kokonaisuutena.


### Vaatimusmäärittelytyön tilaaja
Kyberturvallisuuden koulutusvastaava Karo Saharinen.


### Vaatimusmäärittelyn toimittaja
Tieto- ja viestintäliikenteen oppilas Lauri Rämö.


## Asiakastarina
Paperien pyörittely ja niiden kanssa sähläys alkoi olemaan liian vaivalloista ja asialle on saatava muutos. Sähköinen versio papereista olisi paikallaan, nyt siitä vaan pitäisi saada toimivan oloinen malli.

## Sidosryhmät (Stakeholders) ja profiilikuvaukset (Profile descriptions)

### [Profiili 1](profiili-1)

### [Profiili 2](profiili-2)

### [Profiili 3](profiili-3)

### [Profiili 4](profiili-4)

### [Profiili 5](profiili-5)

### [Profiili 6](profiili-6)


## Sidosryhmäkuva (Stakeholder map)
![sidosryhmäkuva](https://i.imgur.com/NMEEmD7.png)


## Asiakaspolku (Customer Journey)
![Asiakaspolku](https://github.com/k9005/Ohjelmistosuunnittelu-ja-testaus/blob/master/jorneymap.png)



## Tuotteen yleisiä vaatimuksia ja rajoituksia (General Requirements and restrictions)



| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| GENREQ001 | Sivuston mielekäs ulkonäkö | Ulkoasu | Suunnittelija/ohjelmoija | 
| GENREQ002 | Sivuston helppo käyttöisyys | Käyttöliittymä | Sunnittelija/ohjelmoija | 
| GENREQ003 | Tunnuskoodien jakelu | Kirjautuminen | Ylläpito | 
| GENREQ004 | Asiakkaalla pääsy vain omaan arviointi osioon | Kirjautuminen | Ylläpito | 
| GENREQ005 | Vastaavalla opettajalla pääsy kaikkiin arviointi osioihin | Kirjautuminen | Ylläpitö | 



## Yleiset käyttötapaukset (General Use Cases)
*Tekstiä mitä kuvassa tapahtuu*
![](http://i.imgur.com/lcSWJGS.jpg)

| Käyttötapaus | Linkki |
|:-:|:-:|
| Henkilöiden lisääminen arviointi sivustolle |[Use Case 1](Use Case 1)|
| Kirjautuminen arviointi sivustolle |[Use Case 2](Use Case 2)|



## Palveluun liittyvät toiminnalliset vaatimukset (Functional Requirements)



| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ001 | Ohjeet aloitussivu | Sivusto | Ohjelmoija | 
| REQ002 | navigointipalkki | Käyttöliittymä | Ohjelmoija | 
| REQ003 | Tallennus mahdollisuus | Käyttöliittymä | Ohjelmoija | 
| REQ004 | Valmiin raportin lähetys | Käyttöliittymä | Ohjelmoija | 
| REQ005 | Raportin keskeytys ja nollaaminen | käyttöliittymä | Ohjelmoija | 


## Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)


### Suorituskyky? (Performance)


| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Lyhyet vasteajat | Suorituskyky | Server/ohjelmoija | 
| REQ00x | Kevyt ja kompakti koodi | Suorituskyky | Ohjelmoija | 


### Luotettavuus?



| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Automaattinen varmuuskopiointi | Luotettavuus | Server | 
| REQ00x | Sisäänpääsy vain kirjautumalla | Luotettavuus | Ohjelmoija | 



### Tietoturva?



| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Yhteys ainoastaan https:llä | Tietoturva | ServerAdmin | 
| REQ00x | Kirjautumisyritys rajoitus | Tietoturva | Ohjelmoija | 
| REQ00x | Palvelimen palvelunestohyökkäysesto | Tietoturva | ServerAdmin | 



### Käytettävyys


| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Toimivuus yleisimmillä selaimilla | Käytettävyys | Ohjelmoija | 
| REQ00x | Skaalautuva käyttöliittymä | Käytettävyys | Ohjelmoija | 
| REQ00x | Käyttöliittymässä helppo navigoida | Käytettävyys | Ohjelmoija | 
| REQ00x | Värimaailma neutraali ja selkeä | Käytettävyys | Ohjelmoija | 
| REQ00x | Päivitettävyys | Käytettävyys | Ylläpitäjä | 


## Palvelu MockUp-prototyyppi

[Mockup-prototyyppi sivusta](https://ninjastorage.blob.core.windows.net/html/7JHWJ/index.html#60c77c61-57e3-69e2-6bb8-ac84d86a27d3)



## Tärkeimmät tunnistetut ominaisuudet (Features)



| Ominaisuus | Prioriteetti | Muuta |
| :-: | :-: | :-: |
| [Ominaisuus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 5](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 6](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 7](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |



## Julkaisun suunnitelma

| Aika + Ominaisuuus | Kuvaus | Vastuu | Prioriteetti |
|:-:|:-:|:-:|:-:|
| 1.1.201x [Ominaisuus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 1.4.201x [Ominaisuus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 15.4.201x [Ominaisuus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 5.5.201x [Ominaisuus 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |


# Palvelun/ohjelmiston arkkitehtuuri 

### Yleinen sijoittelunäkymä (Deployment diagram )




# Arkkitehtuuriin/teknologiaan liityvät vaatimukset

### Ylläpito (Maintenance)

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Yllläpito | Kuka vastaa | 
| REQ00x | Vaatimus? | Tekninen | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 

### Yleinen tietokantakuvaus (Database ER-diagram)

ER-kaavio



# Testauksen vaatimukset (Testing requirements)

### Testattavuus

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 



# Tunnistetut riskit ja testikohteet

  * Riski -> Testaustarve
  * Vaatimus -> Testaustarve



### Dokumentit, standardit ja lähteet



*Lähteet*

| ID | Lähde | Kuvaus | Linkki | 
|:-:|:-:|:-:|:-:| 
| Id0 | Wikipedia | Vaatimusmäärittely |   https://fi.wikipedia.org/wiki/Ohjelmiston_vaatimusm%C3%A4%C3%A4rittely
- | 
| - | -  | - | 
| - | -  | - | 
| - | -  | - | 


