# h5 Labratakki


## a) Aja tunnilla esitetty ARP hyökkäys ja tutki, miten se toimii.

Otettiin SSH yhteys Kalista Mininet koneeseen ``ssh -X mininet@10.0.2.15``

<img width="1354" height="716" alt="image" src="https://github.com/user-attachments/assets/f33ba857-cbd9-4d34-8833-de073bbf79b9" />

Ajettiin ``ryu-manager ryu.app.simple_switch_13``

<img width="1076" height="224" alt="image" src="https://github.com/user-attachments/assets/27fe6617-29c6-4497-9e64-1e7e8e06ee01" />

ja ``sudo mn --topo single,3 --mac --switch ovsk --controller remote`` toiseen ikkunaan

<img width="1416" height="768" alt="image" src="https://github.com/user-attachments/assets/f5346c4f-d6a9-458f-98dd-6b8832ed7876" />

Nyt voimme testata ``pingall``

<img width="788" height="292" alt="image" src="https://github.com/user-attachments/assets/470ea0c3-d52d-4081-9d0c-8408d8267efa" />

Ja näemme tämän myös ryu-manager ikkunassa

<img width="982" height="398" alt="image" src="https://github.com/user-attachments/assets/a5cce25e-a1b9-4074-8714-21de75c90db0" />

Avataan H1 node komennolla ``xterm h1``

<img width="540" height="400" alt="image" src="https://github.com/user-attachments/assets/872049cb-9130-467d-a22c-3f619e5b17f0" />

Ja katsotaan koneiden MAC osoitteet ``arp –n``

<img width="558" height="386" alt="image" src="https://github.com/user-attachments/assets/72c0aa75-fa8d-43ea-9de0-07f23d28eafb" />

Seuraavaksi avataan H3 node ``xterm h3`` ja laitetaan pakettien välitys päälle ``sysctl -w net.ipv4.ip_forward=1``.

<img width="504" height="366" alt="image" src="https://github.com/user-attachments/assets/12a27f0d-03a2-4daf-a2c4-fddb9744983a" />

Lisätään NAT sääntö joka ohjaa tcp liikenteen ssh portista 22 h3 porttiin 22 ``iptables -t nat -A PREROUTING -p tcp --dport 22 -j REDIRECT --toport 22``

<img width="478" height="48" alt="image" src="https://github.com/user-attachments/assets/bfea0a7b-435b-4ecd-a8b2-31115ae0913b" />

Käynnistetään paketinkaappaus ``tcpdump –i h3-eth0 –w arp-p.pcap &``

<img width="490" height="76" alt="image" src="https://github.com/user-attachments/assets/e7c7099c-82dc-46ae-9638-5fa7f16af091" />

Ja avataan wireshark kuuntelemaan verkkoa ``wireshark &``

<img width="1296" height="558" alt="image" src="https://github.com/user-attachments/assets/54ea6d2d-e10a-4d4d-9bff-76195dcd72ab" />

Käynnistetää valepalvelimen ``sshesame -port 22 -listen_address 0.0.0.0``

<img width="492" height="90" alt="image" src="https://github.com/user-attachments/assets/a57a42ff-9e9a-429b-805b-c5bc3fae3752" />

Avataan erilliselle H3 nodelle arp hyökkäys, joka lähettää jatkuvasti väärennettyjä ARP-vastauksia ``python3 ./arp_poison.py``. Näemme tämän wiresharkissa. 

<img width="1296" height="506" alt="image" src="https://github.com/user-attachments/assets/6cfe4d5f-304c-4770-9d91-0ac441f16a89" />


Ja sitten otetaa yhteys H1:llä H2:seen SSH yhteys ``ssh h2``

<img width="496" height="368" alt="image" src="https://github.com/user-attachments/assets/beea3cfa-4420-4ef3-b1b6-6578c9107073" />

Poistetaan vanha avain ``ssh-keygen –R h2``

<img width="358" height="64" alt="image" src="https://github.com/user-attachments/assets/157a3de6-2d27-44a1-a51e-9292ba523921" />


Ja otetaan SSH yhteys uudestaan ``ssh h2`` jolloin voimme syöttää uuden salasanan.

Tämä näkyy H3:lla

<img width="496" height="272" alt="image" src="https://github.com/user-attachments/assets/0643afc0-a2f7-4ad3-bc5a-b5aa27294e7b" />



#### Lopputulos
Kun H1 yrittää lähettää jotain H2:lle, paketit menevätkin H3:lle ja päinvastoin. H3 on nyt fyysisesti "välissä" ilman että H1 tai H2 huomaavat mitään. 

Tehtävässä käytetty apuna __Claude (Sonnet 5)__ avaamaan komentojen tarkoitusta. 

## b) ICMP Spoofing ja TCP Session Hijacking



### ICMP Spoofing

Menin __scripts__ kansioon ja käynnistin mininetin ``sudo python3 hub_topo.py`` 

<img width="1502" height="512" alt="image" src="https://github.com/user-attachments/assets/e32f8147-bd3e-4bbd-9709-a09d8eb68a58" />

Avasin H1 ja H2 xtermillä.

- H1, ``python3 sniff_icmp.py`` 
- H2, ``ping 10.0.0.1``


Nyt H1 kuuntelee verkkoa ja näkee H2 pinggit. 

<img width="1160" height="352" alt="image" src="https://github.com/user-attachments/assets/eb4dac95-8686-4b98-ba17-9d1f92d1cba3" />

Tämä demonstroi, että ICMP-protokollassa ei ole todennusta. Kuka tahansa, joka näkee liikenteen, voi väärentää vastauksia ja syöttää vääriä tietoja.

### TCP Session Hijacking

Ajetaan seuraavat komennot

- H1, ``python tcp_server.py``
- H2, ``python tcp_client.py``

Jolloin H2 ottaa TCP yhteyden H1:lle, ja näemme sen ``Hello from host 2``

<img width="1268" height="348" alt="image" src="https://github.com/user-attachments/assets/91cbb6c0-93b0-4346-8d3e-a09db54e8122" />

- H3, ``python sniff_tcp_session.py``

Voimme kuunnella tätä keskustelua H3:lla.

<img width="672" height="348" alt="image" src="https://github.com/user-attachments/assets/557ae792-46f8-450d-8f9b-fe8df4e4795b" />

- H3, ``python tcp_hijack.py``

Osa tästä edellä katsoitusta keskustelusta on peräsin itse H3:lta vaikka käikki näyttävät tulevan ja menevän samoihin osoitteisiin.

<img width="644" height="262" alt="image" src="https://github.com/user-attachments/assets/da523343-c752-4cea-a177-edd57da3f53a" />

Jos hyökkääjä (H3) näkee liikenteen, se voi kaapata oikeat numerot ja ottaa jo auki olevan yhteyden haltuunsa tai syöttää siihen omaa dataa.


## c) 02-SDN-DDos_Simulation tryout

Asensin ensin vaatimukset. Siirryin kansioon ``02-SDN-DDos_Simulation tryout``

Ajoin ``sudo python3 simple_tree_top.py``.

<img width="1602" height="250" alt="image" src="https://github.com/user-attachments/assets/8d2ad364-621c-45b6-933f-395b67a30c4a" />

Seuraavaksi käynnistin ryu managerin toisessa ikkunassa.

<img width="1646" height="700" alt="image" src="https://github.com/user-attachments/assets/a63c6818-fda5-4e72-a961-a9c73eb94f8d" />

Sitten ``python tree_topology.py`` ensinmäisessä ikkunassa joka alkoi syöttämään

<img width="1572" height="1052" alt="image" src="https://github.com/user-attachments/assets/06986e4a-ba26-4d3b-b678-e98fb4560252" />

Ja sitten vielä ryu managerin käynnistys uudestaan. 

<img width="2168" height="602" alt="image" src="https://github.com/user-attachments/assets/d1841ee5-7433-4fa0-86de-405900d5459b" />

Arvelen että ryu manager ikkunassa olisi pitänyt saada näkymään jotain. Kävin vielä läpi tehtävän vaatimuksia ja asentelin __Tensorflown__ ja __Kerasin__ uudestaan. En saanut mitään uutta ryu manahgeriin näkymään.

Tehtävä simuloi DDoS-hyökkäyksiä ja niiden torjuntaa SDN-verkossa.

## Lähteet

- Tehtävänanto moodle
- __Network-Security-Lab:__ https://github.com/ssam246/Network-Security-Lab
- __Tero Karvinen:__ https://terokarvinen.com/verkkoon-tunkeutuminen-ja-tiedustelu/
- __DDoS Simulation in a Software Defined Network:__ https://github.com/santhisenan/SDN_DDoS_Simulation
- Claude Sonnet 5




