#TCP/IP- rakenteet

![A253Verkko drawio](https://github.com/dildorababaerova/Verkko-/assets/122268271/04d9d002-71ec-4bf7-9307-0b2bc29d6ca8)

Kuvassa on kuvattu koulun verkon ydinpalvelut yhden luokassa olevan koneen kannalta. Kone Windows 11 - käyttöjärjestelämää käyttävä työasema. Kaaviossa on koneen TCP/IP asetusten ikkuna ja sitten liittyvät palvelimet, joiden IP-osoiteet on saatu DHCP- palvelimelta.
## DHCP- palvelu
Nykyaikaisissa koti- ja ydinverkoissa työasemat saavat tarvitsemansa asetukset **Dynamic Host Configuration Protocol** -protokollaa (DHSP)käyttävältä palvelimelta. Se antaa työasemalle minimissään seuraavat asetukset:

* IP-osoite
* IP-osoitteen verkko- ja koneosaan jakava verkkopeite(maski)
* Lähimmän reitittimen IP osoite eli ns. oletusyhdyskäytävä (Default Gateway)
* Internet -nimipalvelinten (Domain Name Service, DNS) IP- osoitteet

Asetuksessa voi olla myös runsaasti muita koneen toimintaan vaikuttavia asetuksia, mutta yleensä edellä luettellut asetukset riittävät. Nykyisin on käytössä rinnakain IPv4 ja IPv6 osoitteet. Palvelin voi jakaa molempia tai useimmin ainoistaan IPv4 osoitteita.

### DHCP- palvelin toiminta
Käynnistyessään työasema lähettää kaikille lähiverkon koneille osoitetun **DHCP Discovery** -viestin. Jos verkosta löytyy DHCP-palvelin, se vastaa viestiin **DHCP offer**- viestillä, jossa se tarjoaa koneelle IP asetuksia.  Viestin saatuaan työasema lähettää **DHCP Request**- viestin, jolla se tilaa tarjotut asetukset. Loppulisesti asetukset ovat käytettävissä, kun DHCP-palvelin vahvistaa ne **DHCP Acknowledgement**- viestillä.
Työasema saa asetukset käyttöönsävain määrääajaksi (lease time) joka vaihtelee tyyppilisesti puolesta tunnista useisiin vuorokausiin. Kun puolet määräajasta on kulunut, työasema yrittää uusia saamansa lähettämällä DHCP Request -viestin. Jos palvelin vastaa siihen **DHCP Acknowledgement**- viestillä asetusten käyttöä voidaan jatkaa. Jos palvelimen asetuksia on muutettu, se vastaa **DHCP Not Acknowledgement**- viestillä. Silloin vanhojen asetusten käyttöä ei voi enää jatkaa ja asetusten haku alkaa alusta. Näin tehdään myös palvelimelta ei saada mitään viestiä.

## DNS-palvelu
Jokainen organisaatio vastaa omien palvelimiensa nimipalvelusta. Yleisin nimipalvelu on Domain Name Service. Nimipalvelussa käyttäjä tietää palvelimen nimen ja kysyy sitä vastavaa IP-osoitetta palvelimelta. Jos kysely koskee toisen orgatisaation laitetta, kysely välitetään eteenpäin, esim. oman operaatorin niminimipalvelimelle(Forwarder DNS), joka taas lähettää sen tarvittaessa eteenpäin.

![laitetaso drawio](https://github.com/dildorababaerova/Verkko-/assets/122268271/de78f05a-f43e-40d0-b378-fc92d63af522)

Internetissä tietokoneiden nimet ovat hierarkkisia. Täydellisesti muodestettu nimi (Fully Qualified Domain Name, FQDN) on muotoa `kone.organisaatio.verkkotyyppi`. Arkisessa käytössä jätetään vimeinen piste pois koneen nimestä. Esim. Rasekon web-palvelimen nimi olisi FQDN-muodossa `www.raseko.fi.`. Monet organisaatiot eivät kuitenkaan ylläpidä julkista (internetin näkyvää) nimipalvelua, vaan ovat ulkoistaneet sen omalle operattorilleen. Todellisuudessa Rasekon web-palvelinkaan ei ole Rasekon verkossa, vaan web-hotellin palvelimella. Sille on luotu 