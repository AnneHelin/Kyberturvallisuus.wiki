# Käytettävyyden ylläpito

# Varmuuskopiot
Varmuuskopioinnin suunnittelussa huomioitava:

1. Media, johon varmistetaan: nauhat, levyt, pilvipalvelut
2. Miten usein varmuuskopiot tehdään, kuinka kauan varmistaminen kestää -> varmuuskopiointistrategiat

* Täysvarmistus (full backup): kaikki tiedot varmistetaan ja kaikkien tiedostojen arkistointiatribuutti asetetaan
* Differentiaalivarmistus (differential backup): kaikki edellisen täysvarmistuksen jälkeen muuttuneet tiedostot varmistetaan, muttei merkitä varmistetuiksi.
* Inkrementaalivarmistus (incremental backup): edellisen varmistuksen jälkeen muuttuneet tai lisätyt tiedostot varmistetaan ja merkitään varmistetuiksi.

Palauttaminen:

**Differentaalivarmistusstratergiassa** palautetaan ensin täysvarmistus ja sitten viimeisin differentiaalivarmistus. Ajan myötä differentaalivarmistusten ottamiseeen tarvittava aika kasvaa ja kaikkia järjestelmiä ei voi käyttää silloin, kun varmistusta ollaan ottamassa.

**Inkrementaalivarmistuksessa** palautetaan ensin täysvarmistus ja kaikki inkrementaalivarmistukset samassa järjestyksessä kuin ne on otettu. Päivittäisen inkrementaalivarmistuksen vaatima aika pysyy "lyhyenä", mutta palautusaika yleensä pidempi kuin viimeisen differentiaalivarmistuksen tekniikassa.

### Miten hoidetaan varmistusten välillä lisätyt tai muutetut tiedot

Varmistusten välillä muuttuneet tiedot eivät sisälly varmuuskopioihin. Niiden säilymistä voidaan turvata:
1. Vikasietoisilla levyalijärjestelmillä -> **RAID** (Redundant Array of Inexpensive Disks), esim. peilaus (mirroring) tai kahdennus (duplexing) [https://en.wikipedia.org/wiki/Standard_RAID_levels](https://en.wikipedia.org/wiki/Standard_RAID_levels)

2. Ryvästämällä palvelemia (clustering): samat tiedot tallennetaan useamman eri palvelimen muodostamaan ryväkseemn eli klusteriin. Tiedot voidaan tallentaa samanaikaisesti tai site, että päivitys tapahtuu yhteen palvelimeen, josta tiedot kopioidaan muihin palvelimiin (replikointi, replication).

3. Tapahtumakäsittelyä (transaction) tukevia tietokantoja käyttämällä: Tietokantaan tehdyt muutokset (CUD, Create, Update, Delete) kirjoitetaan tietokantatiedoston (datbase file) lisäksi erilliseen tapahtumalokitiedostoon (transaction log), joka sijoitetaan eri fyysiselle levylle tai palvelimelle kuin varsinainen tietokanta.

Palautus: Täysvarmistus + viimeinen differentaalikopio / kaikki inkrementaalikopiot + häntäloki (tail log)

**Palauttamista pitää säännöllisesti testata testiympäristössä**, varnistusmedian sisältö pitää myös verrata alkuperäiseen mediaan -> verify.