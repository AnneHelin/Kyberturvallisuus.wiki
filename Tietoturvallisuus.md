# Tietoturvan määritelmä
Tietoturvan klassiseen määritelmään kuuluu 3 osa-aluetta
1. Luottamuksellisuus (Confidentality)
2. Eheys (Integrity)
3. Käytettävyys (Availability)

Nykyisin ajatellaan, että näiden lisäksi on huolehdittava myös

4. Pääsynvalvonnasta (Access control)
5. Kiistämättömyydestä (Nonrepudiation)

## Luottamuksellisuus
Tiedot ovat vain niihin oikeutettujen henkilöiden käytössä. -> käyttöoikeuksien hallinta

## Eheys 
Tiedot ovat paikkaansa pitäviä ja liittyvät toisiinsa oikealla tavalla.

## Käytettävyys
Tiedot ovat tarvitsijan saatavilla järjellisessä ajassa. Tiedot eivät pääse häviämään tai yhteydet 
tietovarastoihin eivät katkea liian pitkäksi ajaksi.

## Pääsynvalvonta
Ulkopuoliset henkilöt eivät pääse luvatta käyttämään laiteistoja tai tietoverkkoja.

## Kiistämättömyys
Tiedetään kuka tietojärjestelmiä käyttää ja voidaan osoittaa kuka teki muutoksia tietoihin tai katseli niitä -> lokijärjestelmät ja sähköinen tunnistus eli autentikaatio (authentication).

# Riskien hallinta
Tietoturvallisuuden ylläpito on osa riskien hallintaa. Siihen kuuluu riskien tunnistaminen (etsiminen, assesment), niiden vaikutusten arviointi (mitä
vaikuttaa, jos vahinko tapahtuu, evaluation) sekä miten riskeihin reagoidaan ( counter measures).

## Riskikartoitus
Mitä vahinkoja on tapahtunut ja mitä voisi tapahtua -> realisoituneet riskit ja potenttiaaliset riskit.

## Vaikutusten arviointi
Mitä vahingon tapahtuminen aiheuttaa organisaatiolle. Luokitus apuna:

* Hyväksyttävä riski -> ei vaikutusta toimintaan
* Tavanomainen riski -> haittaa toimintaa
* Sietämätön riski   -> toiminta keskeytyy tai päättyy kokonaan, suuria taloudellisia menetyksiä, kenties konkurssi

Luokitus voi olla moniportainen tai yksinkertaistettu, kuten edellä.

## Riskin realisoituminen todennäköisyys
Miten usein riskin todennäköisesti realisoituu esim.

* Äärimmäisen harvoin 1 pistettä
* N. viiden vuoden sisällä 2 pistettä
* Vuoden-parin välein 3 pistettä
* Useammin 4 pistettä

![image](https://user-images.githubusercontent.com/77729495/190670036-ee71bca5-0bee-4797-8130-dcf91b58b799.png)

Organisaation ylin johto määrittelee hyväksyttävän riskin rajat eli kuinka yleinen tai vaikutuksiltaan suuri riski voidaan hyväksyä.

## Riskeihin varautuminen

Riskeihin voi (ainakin ISO standardien mukaan) reagoida ainoastaan 3:lla tavalla

* Hyväksytään riski, otetaan tietoisesti riski, koska vahinko on vaaraton tai äärimmäisen harvoin
* **Pienennetään riski, tehdään varotoimenpiteitä, ettei vahinkoa sattuisi -> varaudutaan**
* Siirretään riski jonkun muun kannettavaksi -> ulkoistaminen tai vastuuvakuutukset

# RASEKO:n tietöjärjestelmät

Rasekolla on n. 400 itsenäistä työasemaa, joitakin omia palvelimia sekä pilveen sijoitettuja tietojärjestelmiä. RASEKO:n tietotekniset palvelut
ylläpitävät kampusalueen verkkoja. Internet-yhteyksiä vastaa 3 vuoden välein kilpailutettava operaattori.

![image](https://user-images.githubusercontent.com/77729495/190671210-28d81783-5ef6-4614-b017-3404e6a72054.png)


## Riskikartoitus
Tehtävänäsi on lähteä ryhmäsi kanssa miettimään riskejä:
* "Mikä tapahtuma voisi vaarantaa tietoturvallisuuden?"
* Mihin tietoturvallisuuden osa-alueeseen tai -alueisiin se vaikuttaisi?"

Kartoituksen apuvälineisiin käytetään mielenkarttoja (maid map), jolloin tapahtumien (incident) väliset yhteydet saadaan näkyviin.

![image](https://user-images.githubusercontent.com/77729495/190671803-694ecda1-4124-493d-8fff-29c627638ce3.png)
