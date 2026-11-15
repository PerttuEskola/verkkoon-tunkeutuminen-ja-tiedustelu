# h4 NFC ja RFID


## a) 
__iPhone 13 mini__
- Puhelimessa on NFC-siru, jota käytetään Apple Payhin, tagien lukemiseen ja esimerkiksi joihinkin avaimiin ja kulkukortteihin. Maksut vaatii Face ID:n tai koodin.


__Pankkikortit__
- Kortissa on kontaktiton NFC- ja EMV-siru. Jokainen maksu käyttää uutta kertakäyttöistä koodia, joten luetuilla tiedoilla ei voi helposti tehdä uutta maksua.


__Passi ja henkilökortti__
- Sisältävät NFC-sirun, jonka avulla voidaan lukea asiakirjan biometrisiä ja virallisia tietoja esim. kasvokuva ja sormenjäljet.


__Abloy PK100 avain__
- Avaimessa on mekaaninen lukitus ja elektroninen tunniste. Käyttää Seos-teknologiaa. 


__K-Plus- ja veikkaus kortti__
- Ainoat lopakostani löytyvät jäsenkortit jotka tukevat nfc:tä, korteissa olevien radioaalto kuvien perusteella. Yleensä tallennettu vain asiakastunnus.


__Apple AirTag__
- NFC sitä varten, että löytäjä voi lukea kadonneen esineen omistajan yhteystiedot air tagista.


__RFID suojattu lompakko__
- Lompakon sisällä on johtava materiaali, joka estää korttien lukemisen sen sisällä.

Jokaisella tuotteella on oma suojauksensa, esimerkiksi salaus, tunnistautuminen (Face ID, tunnusluku) tai mahdollisuus sulkea tai mitätöidä kadonnut tuote. RFID-suojalompakko suojaa passiivisesti vain sisällään olevia kortteja.


## b) 
Application Protocol Data Unit on älykortin ja lukijan välinen viestiyksikkö, ja se määritellään standardissa ISO/IEC 7816-4. Pankkikortit, SIM-kortit, NFC-kortit ja e-passit käyttävät sitä. Viestintä on kysymys-vastaus-tyyppistä, lukija lähettää komennon ja kortti vastaa.

__Komento-APDU (lukijalta kortille)__

- CLA: komennon luokka
- INS: mitä kortin pitää tehdä, esim. lue tai valitse sovellus
- P1 ja P2: tarkentavat parametrit
- Lc: lähetettävän datan pituus
- Data: kortille lähetettävä data
- Le: odotetun vastausdatan pituus


__Vastaus-APDU (kortilta lukijalle)__

- Data: kortin palauttama data
- SW1 ja SW2: tilasana, joka kertoo, onnistuiko komento

Tavallisia tilasanoja ovat ``90 00`` __onnistui__, ``69 82`` __suojaustila ei täyty__ ja ``6D 00`` __komentoa ei tueta__.

Kortin tietoja ei voi lukea mielivaltaisesti, koska kortti vastaa virhekoodilla, jos suojausehdot esim. PIN ei täyty.

Käytetty apuna Claude Sonnet 5.5

## c)
__Unsaflok-haavoittuvuus hotellien avainkorteissa - uutinen vuodelta 2024__

Tietoturvatutkijat löysivät keinon kopioida Dormakaban Saflok-lukkojen avainkortteja. Näitä RFID-lukkoja on noin kolmessa miljoonassa lukossa 13 000 hotellissa ja kodissa ympäri maailmaa. 
Haavoittuvuus löytyi Las Vegasissa järjestetyssä yksityisessä hakkerointitapahtumassa, jossa tutkijaryhmät etsivät heikkouksia hotellihuoneesta ja sen laitteista. 
Väärennettyyn korttiin riitti MIFARE Classic -kortti, kaupallinen kirjoitustyökalu ja NFC-toiminnolla varustettu Android-puhelin Näiden avulla he pystyivät väärentämään pääavaimen, joka avaa kiinteistön kaikki huoneet. 
Haavoittuvuus löydettiin jo vuonna 2022, mutta se julkistettiin myöhemmin. 

Yritin vielä etsiä nykyhetken tietoa asiasta mutta epäilys oli että asia ei ole vielä kokonaan korjattu sillä laitteiden päivittäminen ja vanhojen lukkojen/avainten vaihto on hidasta.


## Lähteet

- Abloy: https://www.abloy.com/global/fi/our-products/products/abloy-pulse-ratkaisu/abloy-pulse-avaimet/avain-pk100 - Luettu 15.11.2026
- Seritag: https://seritag.com/learn/nfc-enabled-phones/iphone-13-mini - Luettu 15.11.2026
- NFC World: https://nfcw.fi/blogi/maksa-nfc-lla/ - Luettu 15.11.2026
- Apple AirTag: https://support.apple.com/en-us/111847 - Luettu 15.11.2026
- Techradar: https://www.techradar.com/pro/security/this-security-flaw-could-let-hackers-unlock-hotel-doors-across-the-world-by-hijacking-keycards - Luettu 15.11.2026
- Claude Sonnet 5.5

