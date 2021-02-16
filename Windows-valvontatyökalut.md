# Sovellusten valvonta
Sovellusten resurssien käyttöä voidaan valvoa useilla eri työkaluilla. Graafisesta käyttöliittymästä saadaan tietoja `Tehtävien hallinnan`- (Task Manager), `Resurssienvalvonnan`- (Resource Monitor) sekä `Suorituskyvyn valvonta`- (Performance Monitor)sovellusten avulla.

## Tehtävien hallinta
Perustyökalu sovellusten toiminnan selvittämiseen on Tehtävien hallinta. Se avataan tehtäväpalkista hiiren 2-painikkeella.

![Tehtävien hallinan aloitusikkuna](https://github.com/MikaVainio/TukiTA/blob/main/Docs/Pictures/1TaskManagerIkkuna.png)

_Valikkorivi(1), välilehdet (2), lajittelupainike (3), käyttäjän käynnistämät sovellukset ja taustapalvelut (5)_


![Suorituskyky-välilehti](https://github.com/MikaVainio/TukiTA/blob/main/Docs/Pictures/2TaskManagerSuorituskyky.png)

_Kuvaajan valinta (1), kuvaaja (2), yksityiskohtaiset tiedot (3), Resurssien valvonnan avauspainike (4)_

Lisätiedot välilehden toimintojen avulla voi tuhota prosessin aliprosesseineen tai määritellä sovelluksen käytössä olevat ytimet. Hiiren 2-painikkeen valikosta löytyy muitakin hyödyllisiä toimintoja, kuten sovelluksen tai palvelun tietojen haku Internetistä. Osa työkaluista, kuten odotusketjun analysointi on tarkoitettu edistyneille sovelluskehittäjille.

![Sovellukset-välilehti](https://github.com/MikaVainio/TukiTA/blob/main/Docs/Pictures/3TaskmanagerLis%C3%A4tiedot.png)

## Resurssimonitori
Resurssimonitorin avulla voidaan seurata kokonaisuuden lisäksi haluttuja ominaisuuksia.

![Resurssimonitori](https://github.com/MikaVainio/TukiTA/blob/main/Docs/Pictures/4ResussiMonitori.png)

_Tarkasteltavaksi valittu Teams-sovellus(1) näkyy kuvaajassa eri värillä (2)_

Monitorista voi tarkastella erikseen haluttuja ominaisuuksia. Esimerkiksi verkko-välilehdeltä saadaan verkko-ongelmien selvittelyyn tarvittavia perustietoja:

![Verkon tiedot Resurssien valvonnassa](https://github.com/MikaVainio/TukiTA/blob/main/Docs/Pictures/5ResurssimonitoriVerkko.png)

_Valvottavan sovelluksen valinta (1), verkkoliikenteen määrä (2), sovelluksen avaamien yhteyksien eli ns. sokettien määrä (3), tilasto liikenteen tavumääristä (4), TCP-yhteyksien tilasto (5), sovelluksen avaamat kuuntelevat UDP-portit (6)_

## Suorituskyvyn valvonta
Mikäli on tarvetta valvoa pidempään jonkin toiminnon suorituskykyä, voidaan ottaa käyttöön erillinen valvontatyökalu, joka mahdollistaa omien kuvaajien, lokitiedostojen ja raporttien luomisen.

![Performance Monitor aloitusikkuna](https://github.com/MikaVainio/TukiTA/blob/main/Docs/Pictures/6PerformanceMonitorAloitusIkkuna.png)

_Kaavion tai raportin valinta (1) ja yleiskatsaus koneen toiminnasta (2)_

![Valvottavan kohteen lisääminen](https://github.com/MikaVainio/TukiTA/blob/main/Docs/Pictures/7PerformanceMonitorLis%C3%A4ys.png)

_Valitaan kaavio (1), lisätään uusi kuvaaja (2), valitaan seurattava tietokone (3), mitattava suure (4), kohde tai yhteenveto (5), lisätään seurantalistaan (6) ja suljetaan ikkuna (7)._

![Valmis kaavio](https://github.com/MikaVainio/TukiTA/blob/main/Docs/Pictures/8PerfMonKaavio.png)

_Viivan värin valinta (1), prosessorin kuormitus (2), käyttäjän käynnistämien sovellusten aiheuttama kuormitus (3)._