### Sovelluksen toiminta
Sovelluksessa käyttäjä voi selata asuntomyynti-ilmoituksia. Ilmoituksia voidaan suodattaa asuntotyypin, huonemäärän, hinnan ja asuinpinta-alan mukaan. Lisäksi ilmoituksia voidaan järjestää päivämäärän, hinnan ja asuinpinta-alan mukaan. Ilmoitusta klikkaamalla käyttäjä pääsee lukemaan ilmoituksen kokonaan. Evästeisiin tallennetaan käyttäjän kolmen viimeisimmän selatun ilmoituksen id:t. Evästeisiin talennettuja id:itä hyödyntämällä, voidaan etusivulla näyttää nämä kyseiset myynti-ilmoitukset käyttäjälle "Viimeksi katottu"-osiossa. Rekisteröitymällä sivulle, käyttäjä voi luoda omia myynti-ilmoituksia ja myöhemmin sekä muokata että poistaa niitä.<br />
<br />
[![app.png](https://raw.githubusercontent.com/ahurm/asunnosta/master/app.png)](https://raw.githubusercontent.com/ahurm/asunnosta/master/app.png)

### Toteutus - Yleinen
Työ toteutettiin paikalliselle Apache web-palvelimelle ja MySQL-tietokantapalvelimelle. Palvelimet pystytettiin XAMPP-ohjelmiston avulla. Toteutus on myös Heroku-pilvipalvelussa käyttäen Apache2 ja PostgreSQL, mutta kuvien latausta ei keretty korjaamaan. Sovellus on toteutettu Laravel-sovelluskehyksellä. Pääaiheita työssä oli:<br />
* Laravel
* PHP
* JavaScript
* HTML
* CSS
* jQuery
* MySQL
* Bootstrap
* Laravel Collective

Lisäksi käytettiin

* [CKEditor 5](https://ckeditor.com/ckeditor-5/) WYSIWYG-tekstieditori myynti-ilmoituksien kuvauksien kirjoittamiseen
* [OpenCage Geocoder API](https://opencagedata.com/) Myynti-ilmoitukseen syötetystä osoitteesta haetaan koordinaatit
* [Leaflet JS-kirjasto](https://leafletjs.com/index.html) Näytetään kartalla asunnon sijainti koordinaattien avulla.
* [bootstrap-multiselect](http://davidstutz.de/bootstrap-multiselect/) Monivalinta pudotusvalikot hakunäkymässä.
* [Font Awesome](https://fontawesome.com/) ikoneita esittämään makuu- ja pesuhuonetta myynti-ilmoituksissa.
<br />

### Toteutus - Laravel - Model

Sovelluksessa käytetään kahta mallia, User ja Listing. Niiden välillä on "One to Many" suhde eli käyttäjällä voi olla useampi myynti-ilmoitus, mutta myynti-ilmoituksella vain yksi tekijä. Alla on havainnollistava kuva.

![models.png](https://github.com/ahurm/asunnosta/blob/master/models.png)
<br />

### Toteutus - Laravel - View

Sovelluksessa käytetään master templatea, johon tuodaan useita eri näkymiä. Vaihtuvissa näkymissä on kirjautumiseen, rekisteröitymiseen ja myynti-ilmoitusten selailuun ja tekemiseen liittyvät näkymät. Alla oleva kuva havainnollista tätä kokonaisuutta.

![views.png](https://github.com/ahurm/asunnosta/blob/master/views.png)

### Toteutus - Laravel - Controller

Ohjaimia sovelluksessa on neljä, joista pääroolissa ListingsController. Se hoitaa myynti-ilmoituksien näyttämisen, poistamisen, tallentamisen ym. PagesController hoitaa home ja about-sivut. SearchControllerin hommana on suodattaa ja järjestää hakutulokset. Lisäksi kirjautumiselle ja rekisteröimiselle on omat ohjaimensa, mutta niitä ei kuvassa esitetä. Ne on tehty make:auth komennolla.  Katso alla oleva kuva.

![controllers.png](https://github.com/ahurm/asunnosta/blob/master/controllers.png)

### Toteutus - Laravel - Route

Alla olevassa kuvassa on esitelty sovelluksen reittilista

[![routelist.png](https://raw.githubusercontent.com/ahurm/asunnosta/master/routelist.png)](https://raw.githubusercontent.com/ahurm/asunnosta/master/routelist.png)

### Toteutus - Käyttöliittymä

Sovelluksessa on yritetty maksimoida käyttöliittymän manipulointi PHP:lla kurssin keskittyessä PHP toteutuksiin. JavaScriptiä ja jQueryä on käytetty vain vähän käyttöliittymässä, pääasiassa API:en käyttöönotossa ja kartan luomisessa JS-kirjaston avulla.<br /><br />
[<-Edellinen](https://github.com/ahurm/asunnosta/wiki)     |     [Seuraava->](https://github.com/ahurm/asunnosta/wiki/UML)