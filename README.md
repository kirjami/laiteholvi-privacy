# Laiteholvi – Tietosuojaseloste / Privacy Policy

[Suomeksi](#suomeksi) · [English](#english)

---

## Suomeksi

**Sovellus:** Laiteholvi (Android, paketti `fi.midestouch.laiteholvi`)
**Kehittäjä:** Mide's Touch
**Yhteystiedot:** easytrail.dev@gmail.com
**Voimassa alkaen:** 7.12.2026

### Lyhyesti

Laiteholvi on offline-sovellus. Kaikki syöttämäsi tiedot pysyvät omalla puhelimellasi. Kehittäjä ei kerää, vastaanota, tallenna tai myy mitään tietoa sinusta tai sovelluksen käytöstä. Sovelluksessa ei ole käyttäjätilejä, mainoksia, seurantaa, analytiikkaa eikä kaatumisraportointia.

### Mitä tietoja sovellus käsittelee

Sovellus tallentaa vain sen, minkä itse syötät tai lisäät:

- laitteiden ja hankintojen tiedot (nimi, merkki, malli, sarjanumero, tuotenumero, ostopäivä, hinta, ostopaikka, takuu, sijainti, kategoria, tunnisteet, muistiinpanot, lainaus- ja huoltotiedot sekä omistushistoria)
- kuvat, kuitit ja PDF-tiedostot, jotka lisäät laitteelle
- tekniset lisätiedot, myös salasanat ja avaimet, jos tallennat niitä
- laitteen yhteystiedot, jos lisäät niitä (esim. IP- ja MAC-osoite, Wi-Fi-verkon nimi, IMEI, puhelinnumero tai SIM, parituskoodit ja hallintaosoitteen tunnukset)

Tiedot tallennetaan puhelimen sovelluskohtaiseen tallennustilaan (Room-tietokanta ja tiedostot). Muut sovellukset eivät pääse niihin. Sovellus ei lue yhteystietojasi, sijaintiasi, mikrofonia tai selaushistoriaasi.

### Missä tiedot ovat ja mihin ne eivät mene

- Tiedot eivät lähde puhelimesta minnekään, ellet itse vie niitä (ks. alla).
- Sovelluksessa ei ole palvelinta eikä pilvipalvelua. Android-pilvivarmuuskopiointi on poissa käytöstä (`allowBackup=false`).
- Sovellus ei sisällä mainos-, analytiikka- tai seurantakirjastoja eikä kolmansien osapuolten palveluita.

### Salasanat ja avaimet

Kentät, joiden nimi viittaa salasanaan, avaimeen, PIN-koodiin tai koodiin, salataan Androidin Keystore-järjestelmällä (AES-256-GCM) ja näytetään oletuksena peitettyinä. Salausavain pysyy puhelimen laitteistotuetussa Keystoressa eikä siirry laitteelta toiselle.

### Sovelluslukko ja biometriikka

Voit halutessasi ottaa käyttöön sovelluslukon tai paljastuslukon. Ne käyttävät Androidin järjestelmän tunnistautumista (sormenjälki, kasvot tai näytön lukitus). Sovellus ei saa eikä tallenna biometrisiä tietojasi. Se saa järjestelmältä vain tiedon, onnistuiko tunnistautuminen.

### Oikeudet

- **Kamera:** sovellus ei pyydä kameralupaa. Kuvaus käyttää puhelimen omaa kamerasovellusta, ja vain valitsemasi kuva palaa Laiteholviin.
- **Kuvat ja tiedostot:** kuvia ja PDF:iä valitaan Androidin järjestelmävalitsimella. Sovellus saa vain ne tiedostot, jotka itse valitset tai jaat sovellukselle.
- **Ilmoitukset:** takuun päättymisestä ja erääntyneistä lainoista muistutetaan paikallisesti. Ilmoitukset syntyvät puhelimessa, eikä niihin liity palvelinta.
- **Verkko (`INTERNET`, `ACCESS_NETWORK_STATE`, `ACCESS_LOCAL_NETWORK`):** käytetään vain perhejakoon (ks. alla). Sovellus ei itse muodosta yhteyksiä internetiin. Asetusten "Tietosuojaseloste"-linkki avaa tämän sivun puhelimesi selaimessa, laitteen tiedoissa oleva "Hae hintaa" -painike avaa Hinta.fi:n hakutulokset selaimessa ja laitteen IP- tai hallintaosoitteen vieressä oleva "Avaa selaimessa" -painike avaa tallentamasi osoitteen selaimessa (yleensä oman laitteesi hallintasivu kotiverkossa). Näissä tapauksissa selain, ei Laiteholvi, muodostaa yhteyden, ja vain napauttaessasi. Hinta.fi:lle lähtee vain hakusana (laitteen merkki ja malli tai nimi), ei muita tietoja; Laiteholvi ei lähetä osoitteeseesi mitään.

### Perhejako

Perhejako on valinnainen. Kun käytät sitä, kaksi pariutettua puhelinta synkronoi tiedot suoraan keskenään samassa kotiverkossa.

- Tiedot kulkevat salattuna (oma kättely, ECDH P-256 ja AES-256-GCM) kahden puhelimesi välillä. Mikään palvelin tai kehittäjä ei näe niitä.
- Pariutus tehdään syöttämällä toisen puhelimen näyttämä kertakäyttöinen koodi.
- Salasanojen ja avainten jako on oletuksena pois päältä, ja voit ottaa sen käyttöön laitekohtaisesti.
- Perhejako toimii vain, kun molemmat puhelimet ovat samassa lähiverkossa ja perhejako-näkymä on auki. Poistaessasi pariutuksen jako loppuu.

### Varmuuskopiot ja tietojen jakaminen

Voit viedä tiedot ZIP-tiedostoon (Asetukset > Vie varmuuskopio) ja tuoda ne takaisin. Tiedosto tallentuu sinne, minne itse valitset. Salaiset kentät voi suojata varmuuskopion salasanalla (PBKDF2 ja AES-256-GCM) tai jättää pois. Vastaat itse varmuuskopioiden ja PDF-vakuutusraporttien säilyttämisestä ja jakamisesta. Jos jaat tiedoston toiselle sovellukselle tai henkilölle, sen tietosuoja ei enää ole Laiteholvin hallinnassa.

### Tietojen säilytys ja poisto

Tiedot säilyvät puhelimessa, kunnes poistat ne tai poistat sovelluksen. Sovelluksen poistaminen poistaa kaikki sen tallentamat tiedot ja kuvat. Jos haluat säilyttää ne, ota ennen poistoa ZIP-varmuuskopio. Koska kehittäjä ei vastaanota tietojasi, hänellä ei ole mitään, mitä hän voisi poistaa tai luovuttaa.

### Lapset

Sovellus ei ole suunnattu lapsille eikä kerää tietoa kenestäkään.

### Google Play

Jos lataat sovelluksen Google Playsta, Google voi käsitellä asennukseen liittyviä tietoja omien ehtojensa mukaan. Tämä ei liity sovelluksen toimintaan, eikä kehittäjä saa tietoja sovelluksen käytöstä.

### Muutokset

Jos sovellus joskus alkaisi käsitellä tietoja eri tavalla, tämä seloste päivitetään ennen muutosta ja päivämäärä yllä vaihdetaan. Muutoksista kerrotaan myös sovelluksen päivityksen yhteydessä.

### Yhteydenotto

Kysymykset tietosuojasta: easytrail.dev@gmail.com

---

## English

**App:** Laiteholvi (Android, package `fi.midestouch.laiteholvi`)
**Developer:** Mide's Touch
**Contact:** easytrail.dev@gmail.com
**Effective:** 7 December 2026

### In short

Laiteholvi is an offline app. Everything you enter stays on your own phone. The developer does not collect, receive, store or sell any information about you or how you use the app. There are no user accounts, ads, tracking, analytics or crash reporting.

### What data the app handles

The app stores only what you enter or add yourself:

- details of your devices and purchases (name, brand, model, serial number, product number, purchase date, price, store, warranty, location, category, tags, notes, loan and service details, and ownership history)
- photos, receipts and PDF files you attach to a device
- technical extra fields, including passwords and keys if you choose to store them
- a device's connection details if you add them (e.g. IP and MAC address, Wi-Fi network name, IMEI, phone number or SIM, pairing codes and credentials for its management page)

The data is kept in the app's private storage on your phone (a Room database and files). Other apps cannot access it. The app does not read your contacts, location, microphone or browsing history.

### Where the data is, and where it does not go

- Your data does not leave your phone unless you export it yourself (see below).
- The app has no server and no cloud service. Android cloud backup is disabled (`allowBackup=false`).
- The app contains no advertising, analytics or tracking libraries and no third-party services.

### Passwords and keys

Fields whose name refers to a password, key, PIN or code are encrypted with the Android Keystore system (AES-256-GCM) and are masked by default. The encryption key stays in the phone's hardware-backed Keystore and does not move from one device to another.

### App lock and biometrics

You may optionally turn on an app lock or a reveal lock. They use Android's system authentication (fingerprint, face or screen lock). The app does not receive or store your biometric data. It only learns from the system whether authentication succeeded.

### Permissions

- **Camera:** the app does not request the camera permission. Taking a photo uses your phone's own camera app, and only the photo you take is returned to Laiteholvi.
- **Photos and files:** images and PDFs are chosen with Android's system picker. The app only gets the files you pick or share with it.
- **Notifications:** reminders about warranties ending and overdue loans are generated locally on your phone; no server is involved.
- **Network (`INTERNET`, `ACCESS_NETWORK_STATE`, `ACCESS_LOCAL_NETWORK`):** used only for family sharing (see below). The app itself makes no connections to the internet. The "Tietosuojaseloste" (privacy policy) link in Settings opens this page in your phone's browser, the "Hae hintaa" (search price) button on a device opens Hinta.fi search results in the browser, and the "Avaa selaimessa" (open in browser) button next to a device's IP or management address opens the address you saved (usually your own device's management page on your home network). In these cases the browser, not Laiteholvi, makes the connection, and only when you tap. Only the search words (the device's brand and model, or its name) are sent to Hinta.fi, nothing else; Laiteholvi sends nothing to your saved address.

### Family sharing

Family sharing is optional. When you use it, two paired phones synchronise directly with each other on the same home network.

- Data travels encrypted (a custom handshake with ECDH P-256 and AES-256-GCM) between your two phones. No server and no developer can see it.
- Pairing is done by typing a one-time code shown on the other phone.
- Sharing of passwords and keys is off by default and can be turned on per device.
- Family sharing works only when both phones are on the same local network and the family sharing screen is open. Removing the pairing ends sharing.

### Backups and sharing data

You can export your data to a ZIP file (Settings > Export backup) and import it back. The file is saved wherever you choose. Secret fields can be protected with a backup password (PBKDF2 and AES-256-GCM) or left out. You are responsible for storing and sharing your backups and PDF insurance reports. If you give a file to another app or person, Laiteholvi no longer controls its privacy.

### Retention and deletion

Your data stays on the phone until you delete it or uninstall the app. Uninstalling removes all data and images the app stored. If you want to keep your data, make a ZIP backup before uninstalling. Because the developer does not receive your data, there is nothing on the developer's side to delete or hand over.

### Children

The app is not directed at children and does not collect information about anyone.

### Google Play

If you download the app from Google Play, Google may process installation-related data under its own terms. This is unrelated to how the app works, and the developer receives no data about your use of the app.

### Changes

If the app ever begins to handle data differently, this policy will be updated before the change and the date above will be changed. Changes will also be mentioned in the app update notes.

### Contact

Privacy questions: easytrail.dev@gmail.com
