# WinScp ftp-asiakasohjelmisto

## Asentaminen
Ohjelma ladataan URL-osoitteesta `https://winscp.net/eng/download.php`.

![WinScp:n lataussivu](https://github.com/MikaVainio/TukiTA/blob/main/Docs/Pictures/Lataus.png)

1. Paina latauspainiketta

## Käyttöliitymä

![WinSCP käyttöliittymä](https://github.com/MikaVainio/TukiTA/blob/main/Docs/Pictures/K%C3%A4ytt%C3%B6liittym%C3%A4.png)

1. Otsikkopalkki
2. Valikkorivi
3. Painikevalikko
4. Istuntovälilehdet
5. Oman koneen kansiot
6. FTP-palvelimen kansiot

| Numero | Osa |
|---|---|
1 | Otsikkopalkki
2 | Valikkorivi

Koodilohko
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

```sql
SELECT *
FROM dbo.user
WHERE firstname LIKE '%Miik%'
```