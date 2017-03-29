# Vaatimusmäärittely


## Sisällysluettelo

* [Asiakastarina](https://github.com/k9005/Ohjelmistosuunnittelu-ja-testaus/wiki/vaatimusmaarittely#asiakastarina)
* [Sidosryhmät ja profiilikuvaukset](https://github.com/k9005/Ohjelmistosuunnittelu-ja-testaus/wiki/vaatimusmaarittely#sidosryhm%C3%A4t-stakeholders-ja-profiilikuvaukset-profile-descriptions)
* [Sidosryhmäkuva](https://github.com/k9005/Ohjelmistosuunnittelu-ja-testaus/wiki/vaatimusmaarittely#sidosryhm%C3%A4kuva-stakeholder-map)
* [Asiakaspolku](https://github.com/k9005/Ohjelmistosuunnittelu-ja-testaus/wiki/vaatimusmaarittely#asiakaspolku-customer-journey)
* [Yleinen käyttötapaus](https://github.com/k9005/Ohjelmistosuunnittelu-ja-testaus/wiki/vaatimusmaarittely#yleiset-k%C3%A4ytt%C3%B6tapaukset-general-use-cases)
* [Yleiset toiminnalliset vaatimukset](https://github.com/k9005/Ohjelmistosuunnittelu-ja-testaus/wiki/vaatimusmaarittely#palveluun-liittyv%C3%A4t-toiminnalliset-vaatimukset-functional-requirements)
* [Yleiset ei-toiminnalliset vaatimukset](https://github.com/k9005/Ohjelmistosuunnittelu-ja-testaus/wiki/vaatimusmaarittely#palveluun-liittyv%C3%A4t-ei-toiminnalliset-vaatimukset-non-functional-requirements)
* [Palvelu MockUp](https://github.com/k9005/Ohjelmistosuunnittelu-ja-testaus/wiki/vaatimusmaarittely#palvelu-mockup-prototyyppi)
* [Touchpoint](https://github.com/k9005/Ohjelmistosuunnittelu-ja-testaus/wiki/vaatimusmaarittely#touchpoint-kuva)
* [Tärkeimmät ominaisuudet](https://github.com/k9005/Ohjelmistosuunnittelu-ja-testaus/wiki/vaatimusmaarittely#t%C3%A4rkeimm%C3%A4t-tunnistetut-ominaisuudet-features)
* [Julkaisun suunnitelma]()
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

[Kiinnostunut opettaja](profiili-1)

[Vastustava opettaja](profiili-2)

[Hälläväliä oppilas](profiili-3)

[Erinomainen oppilas](profiili-4)

[Metsuri yrityksen johtaja](profiili-5)

[Multimijonääri](profiili-6)


## Sidosryhmäkuva (Stakeholder map)
![sidosryhmäkuva](https://i.imgur.com/NMEEmD7.png)


## Asiakaspolku (Customer Journey)
![Asiakaspolku](https://github.com/k9005/Ohjelmistosuunnittelu-ja-testaus/blob/master/jorneymap.png)

## Touchpoint kuva
Opinnäytetyön tekijän näkökulmasta.
![Opinnäytetyön kekijän näkökulma](https://github.com/k9005/Ohjelmistosuunnittelu-ja-testaus/blob/master/Untitled%20Diagram.jpg)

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
| Henkilöiden lisääminen arviointi sivustolle |[Lisääminen](UseCase1)|
| Kirjautuminen arviointi sivustolle |[Kirjautuminen](Usecase2)|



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
| REQ006 | Lyhyet vasteajat | Suorituskyky | Server/ohjelmoija | 
| REQ007 | Kevyt ja kompakti koodi | Suorituskyky | Ohjelmoija | 


### Luotettavuus?



| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ008 | Automaattinen varmuuskopiointi | Luotettavuus | Server | 
| REQ009 | Sisäänpääsy vain kirjautumalla | Luotettavuus | Ohjelmoija | 



### Tietoturva?



| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ010 | Yhteys ainoastaan https:llä | Tietoturva | ServerAdmin | 
| REQ011 | Kirjautumisyritys rajoitus | Tietoturva | Ohjelmoija | 
| REQ012 | Palvelimen palvelunestohyökkäysesto | Tietoturva | ServerAdmin | 



### Käytettävyys


| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ013 | Toimivuus yleisimmillä selaimilla | Käytettävyys | Ohjelmoija | 
| REQ014 | Skaalautuva käyttöliittymä | Käytettävyys | Ohjelmoija | 
| REQ015 | Käyttöliittymässä helppo navigoida | Käytettävyys | Ohjelmoija | 
| REQ016 | Värimaailma neutraali ja selkeä | Käytettävyys | Ohjelmoija | 
| REQ017 | Päivitettävyys | Käytettävyys | Ylläpitäjä | 


## Palvelu MockUp-prototyyppi

[Mockup-prototyyppi sivusta](https://ninjastorage.blob.core.windows.net/html/7JHWJ/index.html#60c77c61-57e3-69e2-6bb8-ac84d86a27d3)


## Tärkeimmät tunnistetut ominaisuudet (Features)



| Ominaisuus | 
| :-: |
| [Töiden löytyminen palvelusta](pilvifeature) |
| [Arviointien lisäys/poisto](arviointimuokattavuusfeature) |
| [Navigointi](Navifeature) |

## Julkaisun suunnitelma

| Aika + Ominaisuuus | Kuvaus | Vastuu | Prioriteetti |
|:-:|:-:|:-:|:-:|
| 1.1.201x [Ominaisuus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 1.4.201x [Ominaisuus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 15.4.201x [Ominaisuus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |












### Dokumentit, standardit ja lähteet



*Lähteet*

| ID | Lähde | Kuvaus | Linkki | 
|:-:|:-:|:-:|:-:| 
| Id0 | Wikipedia | Vaatimusmäärittely |   https://fi.wikipedia.org/wiki/Ohjelmiston_vaatimusm%C3%A4%C3%A4rittely
- | 
| - | -  | - | 
| - | -  | - | 
| - | -  | - | 


