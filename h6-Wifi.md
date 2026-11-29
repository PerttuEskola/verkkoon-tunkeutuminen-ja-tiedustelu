# h6 Wifi

## a) Tutustu wifi challenge lab 2.1 harjoitus ympäristöön ja käytä tarvittaessa hyväksesi jo olemassa olevia ohjeita.


Tein 4 ensinmäistä 

<img width="1350" height="521" alt="image" src="https://github.com/user-attachments/assets/34cc5c7f-7599-46f4-8a26-08f92a4afed6" />


### Introduction 

#### 00. What is the contents of the file /root/flag.txt on the VM?

Tehtävä vaati vain oikean tiedoston löytämisen ja sen siällä oli vastaus. 

<img width="598" height="132" alt="image" src="https://github.com/user-attachments/assets/5ce706ee-59a4-451c-9708-255e29316697" />


__Vastaus: flag{2162ae75cdefc5f731dfed4efa8b92743d1fb556}__

### Recon

#### 01. What is the channel that the wifi-global Access Point is currently using?

Loin kansion johon kaapatutu tiedot tallennetaan.``mkdir ~/wifi``

Ajetaan komento joka laittaa wifi kortin monitorointi tilaan ``sudo airmon-ng start wlan0``

Ja komento joka skannaa löydetyt WiFi-verkot ja niihin yhdistetyt laitteet ``sudo airodump-ng wlan0mon -w ~/wifi/scan --manufacturer --wps --band abg``

Nyt voimme löytää __wifi-globalin__ ja vastaukseksi __44__
<img width="1027" height="525" alt="image" src="https://github.com/user-attachments/assets/23f59e4b-d8f5-4fb5-8829-fe1cd9641dce" />


__Vastaus: 44__

#### 02. What is the MAC of the wifi-IT client?
Löydämme aikasemman tehtävän scannauksesta __wifi-IT__ clientin ja näemme sen kanavan __11__
<img width="1180" height="170" alt="image" src="https://github.com/user-attachments/assets/4f8333ac-6096-4595-a23e-1fda00af7b57" />

Voimme ajaa scannauksen pelkästään __11__ kanavaan ``sudo airodump-ng wlan0mon -w ~/wifi/scanc11 --manufacturer --wps -c11``

Näemme wifi-IT MAC osoitteen uudesta scannauksesta
<img width="1025" height="385" alt="image" src="https://github.com/user-attachments/assets/2ce128be-1694-4cb0-8ad9-ea94eac71d18" />


__Vastaus: 10:F9:6F:AC:53:52__


#### 03. What is the probe of 78:C1:A7:BF:72:46?

Tähän vastaus löyty edellisen osion skannauksesta.

<img width="1023" height="103" alt="image" src="https://github.com/user-attachments/assets/6525734c-993e-49d9-8b1c-82d341774f38" />

__Vastaus: wifi_offices__




#### 04. What is the ESSID of the hidden AP (mac F0:9F:C2:6A:88:26)?

Kyseinen MAC osoite löytyy kanavalta __11__
<img width="995" height="134" alt="image" src="https://github.com/user-attachments/assets/4eb4858c-6069-4d76-a66f-7231e8b3ef32" />

Muokataan sanalistaajotta jokaisen rivin ensinmäiselle sanalle liitetään etuliite _wifi-_ ``cat ~/rockyou-top100000.txt | awk '{print "wifi-" $1}' > ~/wifi-rockyou.txt``

Monitorointi tila päälle ``sudo airmon-ng start wlan0``

Kohdistetaan kanavaan 11 ``sudo iwconfig wlan0mon channel 11``

Ja ajetaan työkalu uudella listalla kohteesee ``sudo mdk4 wlan0mon p -t F0:9F:C2:6A:88:26 -f ~/wifi-rockyou.txt``

Työkalu löytää nimen nopeasti. 
<img width="1015" height="297" alt="image" src="https://github.com/user-attachments/assets/be5efe4b-1435-45e7-a2ef-776b21324102" />

__Vastaus wifi-free__



### b) Kirjoita raportti siitä mitä opit ja mitkä asia yllättivät sinut kun tutustuit harjoitukseen.

- Wifi turvatoimet ovat aika pienet kuten ESSID:n piilottaminen, eivät oikeasti tuo lisäturvaa. 04 tehtävässä se selvitettiin erittäin nopeasti nimi listan avulla. 
- Pelkkä verkkojen kuuntelu riittää usein paljastamaan yllättävän paljon: tukiasemien nimet, kanavat, salaustyypit, WPS-tilan ja laitteiden valmistajat MAC-osoiteiden perusteella.
- Ydistetyt laitteet voivat vuotaa tietoa itsestään, joissa näkyy aiemmin käytettyjen verkkojen nimiä.


### c) Miten suhtautumisesi WLanin turvallisuuteen muuttui sen jälkeen kun teit harjoitukset?

- Joku verkkoja skannaava saa aika paljon tietoa irti pelkällä skannausella. Pystyy helposti pienellä työllä saada vielä enenmän.
- Tietoa verkon laitteista ja niiden käyttäjistä saa erittäin helposti.
- Jos pienellä työllä saa jo jonkun verran, niin voi syvemmällä tutkimisella ja hyökkäämisellä saada varmasti vielä enenmän ja vielä tarkempaa tietoa.

### Lähteet

- __WiFiChallenge Lab:__ https://lab.wifichallenge.com/challenges
- __Walkthrough:__ https://r4ulcl.com/posts/walkthrough-wifichallenge-lab-2.0/#01-what-is-the-channel-that-the-wifi-global-access-point-ap-is-currently-using








