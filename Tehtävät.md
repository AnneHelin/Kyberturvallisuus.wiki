**Kyberturvallisuuden ylläpitäminen**
Kyberturvallisuuden ylläpitäminen

Käytettävyyden varmistaminen
Laadi kirjallinen ohje opiskelijalle, miten hän voi huolehtia ohjelmointitöidensä varmistamisesta. Ohjeista
Github-repositorion käyttäminen sekä tallennus opiskelijan OneDrive-palveluun.

Palomuuriasetukset
Koneiden palomuurin pitää päästää PostgreSQL-palvelimeen menevä liikenne sisään luokan IP-osoitteista.
Muista osoitteista tuleva liikenne hylätään. Määrittele palvelimen asetustiedostot (pg_hba.conf ja
postgresql.conf) siten, että liikenne on mahdollista paikallisesta koneesta, luokan koneista ja VMWaren
NAT-verkosta.

Tee sääntö, joka sallii liikenteen Microsoft SQL Server:n oletusporttiin, mutta älä ota asetusta käyttöön.

Dokumentoi palomuurisäännöt ja asetustiedostoihin tehdyt muutokset. Jos luokan asennus ei ole tässä
kohtaa valmis, voi tehdä virtuaalikoneen, johon PostgreSQL-palvelin asennetaan ja tehdä tarvittavat
konfiguraatiomuutokset siellä.

Avoimien porttien selvittäminen

Koneissa ei saa olla ylimääräisiä avoimia portteja, joita mahdollinen tunkeutuja voisi hyödyntää. Selvitä
mitä portteja koneet kuuntelevat ja mihin tarkoitukseen niitä käytetään.

Dokumentoi avoimet portit ja sovellukset sekä niitä käyttävät palvelinsovellukset.

Keskitetty virustorjunta

Ota F-Securen keskitetty virustorjunta käyttöön koneissa. Tulevaisuudessa tilaan asennetaan
testausympäristö, jossa on 3 palvelinta ja 10 työasemaa. Tässä vaiheessa senna Active Directory,
virtustorjuntapalvelin ja työasema. Jos jallintaohjelma antaa hälytyksen viruksesta yhdellä palvelimista,
jossa on käyttäjien kotihakemistot, miten toimit?

Salaus

Laadi ohjelmoijalle ohje, miten hän voi laskea SHA256-varmisteen rakentamastaan ohjelmistopaketista ja
tallentaa sen repositorionsa lataussivulle (repositorioon tallentamista ei tarvitse ohjeistaa).
Liikenteen analysointi
Miten lähtisit selvittämään tilannetta, jos luokan verkko yllättäen ruuhkautuisi, mutta muualla talossa ei
esiintyisi ongelmia. Kuvaa, mitä tekisit:
• Aktiivilaitteiden suhteen?
• Mitä työkaluja käyttäisit liikenteen selvittämiseen?
• Edellyttääkö se ilmoitusten tekemistä ja kenelle asiasta pitäisi mahdollisesti ilmoittaa?

Haavoittuvuudet

Luokkaa käyttävä opettaja haluaisi lisätä luokan koneisiin Adobe Acrobat Reader -ohjelman. Hän haluaisi
käyttää 2017 julkaistu versiota, jonka käyttöliittymässä on enemmän ominaisuuksia kuin nykyisessä. Olisiko
sen asentaminen mielestäsi turvallista, vai olisiko siinä mahdollisesti jokin haavoittuvuus? Selvitä asia ja
perustele ratkaisusi asennuspyyntöön.

Päivitykset

Tarkoituksenasi on asentaa organisaatiosta puuttuvat päivitykset sekä työasemiin, että palvelimiin. Miten
aiot päivityksen hoitaa? Kuvaa päivitys sekä palvelimen avulla, että ilman.

Tietosuoja

Kaverisi harrastaa paikallishistorian tutkimusta ja on luomassa Kuuterselän eläkeläiset ry:lle tietokantaa
paikkakunnan mahtisuvuista Huuskosista, Töttermaneista ja Möttösistä. Miten tietosuojalaki ja EU:n
tietosuoja-asetus vaikuttavat tietojen keräämiseen, tallentamiseen ja käsittelyyn. Tee kaverillesi muistilista:
mihin tietoihin tarvitaan suostumus, minkälainen suostumus pitää olla ja miten sen voi saada. Kaverisi
haluaisi kerätä mm. seuraavia tietoja: Nimitiedot, syntymä- ja kuolinvuosi, ammatti, seurakunta, oliko
punaisten vai valkoisten puolella sisällissodassa, osallistuiko siihen, mitä puoluekantaa edustaa, kuuluuko
ammattiyhdistysliikkeeseen, oliko suojeluskuntalainen, Lotta tai käpykaartilainen toisen maailmansodan
aikana. Tutkimusaineistossa on jo edesmenneitä, mutta joitakin on edelleen elossa. Muuttuisiko tilanne, jos hän keräisi tietoja vain itselleen. 

Organisaation tietotekninen ympäristö

Tehtävänäsi on rakentaa luokkaan A253 ohjelmoinnin opetuksessa tarvittava ympäristö. Luokan
varus- ja sovellusohjelmat ovat seuraavat:
• Käyttöjärjestelmä Windows 10 Enterprise 64 bit, 22H2, US-English suomalaisin maa-
asetuksin
• VMWare Workstation Pro 17
• Visual Studio Community 2022, workloads: Universal Windows Platform development, .Net
desktop development, Node.js development, Data storage and processing
• Visual Studio Code, viimeisin julkaisu
• Git, asetetaan editoriksi Visual Studio code
• Microsoft Office 2019: Word, Excel ja PowerPoint, kaikki asennetaan paikallisesti
• PostgreSQL-palvelin versio 14, ohjelmointikielten tuki, ajurit (ODBC, JDBC, .NET) sekä
PostGIS:n viimeisin versio
• Github Desktop, viimeisein versio
• Python 3.9 kokonaisuudessaan asennettuna kaikille käyttäjille ja polkumääritykset
päivitettyinä.
• ShareX, viimeisin julkaisu
• Draw.io desktop, viimeisin julkaisu
• Selaimet: Edge, Chrome, Firefox
• GPG4Win-salausohjelmisto
• WinSCP-tiedonsiirto-ohjelma
Luo lista asennetuista ohjelmista versiotietoineen.

