# WinScp ftp-asiakasohjelmisto
Ohjelma on tarkoitettu FTP-protokollaan perustuvien palvelinten asiakasohjelmistoksi. Sen avulla ladataan koulun FTP-palvelimelta `ftp://itftp.raisioakk.fi` virtuaalikoneita ja asennusmedioita. Palvelin käyttää perinteistä FTP-protokollaa ja kuuntelee porttia 21.

## Asentaminen
Ohjelma ladataan URL-osoitteesta `https://winscp.net/eng/download.php` tai sen voi etsiä hakukoneella.

![Google-haku](https://github.com/MikaVainio/TukiTA/blob/main/Docs/Pictures/Googlehaku.png)

1. Kirjoita hakusanaksi WinScp 
2. Siirry lataussivulle

***


![WinScp:n lataussivu](https://github.com/MikaVainio/TukiTA/blob/main/Docs/Pictures/Lataus.png)

1. Paina latauspainiketta

***
![Lisenssin hyväksyminen](https://github.com/MikaVainio/TukiTA/blob/main/Docs/Pictures/Lisenssi.png)

Hyväksy lisenssi painamalla `Accept`-painiketta

***
![Asennusvaihtoehdot](https://github.com/MikaVainio/TukiTA/blob/main/Docs/Pictures/Asetukset.png)

1. Valitse täysi asennus
2. Paina `Next`-painiketta

***

![Käyttöliittymän valinta](https://github.com/MikaVainio/TukiTA/blob/main/Docs/Pictures/K%C3%A4ytt%C3%B6liittym%C3%A4nValinta.png)

1. Valitse `Commander`-käyttöliittymä
2. Paina `Next`-painiketta

***

## Käyttöliitymä

![WinSCP käyttöliittymä](https://github.com/MikaVainio/TukiTA/blob/main/Docs/Pictures/K%C3%A4ytt%C3%B6liittym%C3%A4.png)


| Numero | Osa |
|---|---|
1 | Otsikkopalkki
2 | Valikkorivi
3 | Painikevalikko
4 | Istuntovälilehdet
5 | Paikallisen (oman) koneen kansiot
6 | Etäjärjestelmän (palvelimen) kansiot


### Asetusten yhteenveto
```
Destination location:
      C:\Program Files (x86)\WinSCP

Setup type:
      Typical installation

Selected components:
      WinSCP application
      Drag & drop shell extension (allows direct downloads, may require restart)
      Pageant (SSH authentication agent)
      PuTTYgen (key generator)
      Translations

Additional tasks:
      Enable automatic check for application updates (recommended)
         Enable collecting anonymous usage statistics
      Create a desktop icon
      Add upload shortcut to Explorer's 'Send to' context menu
      Register to handle URL addresses

Initial user settings (can be changed later)
      Commander
```
## Yhteyden määrittely
FTP-palvelimen yhteys määritellään istuntovälilehtien avulla. Asennuksen jälkeen ohjelma pyytää ensimmäisen FTP-palvelimen tiedot:

![Uuden yhteyden määrittely](https://github.com/MikaVainio/TukiTA/blob/main/Docs/Pictures/Yhteys.png)


| Numero | Asetus tai toiminto | Arvo |
|---|---|---|
1 | Protokollan valinta | FTP
2 | Salaus | Ei salausta (No Encryption)
3 | Palvelimen nimi | itftp.raisioakk.fi
4 | Palvelimen portti | 21 (FTP:n oletus)
5 | Käyttäjätunnus | itedu
6 | Salasana | Q2werty 
7 | Tallennuspainike 
8 | Yhteydenmuodostuspainike 
