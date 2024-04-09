#TCP/IP- rakenteet

![A253Verkko drawio](https://github.com/dildorababaerova/Verkko-/assets/122268271/04d9d002-71ec-4bf7-9307-0b2bc29d6ca8)

Kuvassa on kuvattu koulun verkon ydinpalvelut yhden luokassa olevan koneen kannalta. Kone Windows 11 - käyttöjärjestelämää käyttävä työasema. Kaaviossa on koneen TCP/IP asetusten ikkuna ja sitten liittyvät palvelimet, joiden IP-osoiteet on saatu DHCP- palvelimelta.
## DHCP- palvelu
Nykyaikaisissa koti- ja ydinverkoissa työasemat saavat tarvitsemansa asetukset ** Dynamic Host Configuration Protocol** -protokollaa (DHSP)käyttävältä palvelimelta. Se antaa työasemalle minimissään seuraavat asetukset:

* IP-osoite
* IP-osoitteen verkko- ja koneosaan jakava verkkopeite()maski
* Lähimmän reitittimen IP osoite eli ns oletusyhdyskäytävä (Default Gateway)
* Internet -nimipalvelinten (omain Name Service, DNS) IP- osoitteet

Asetuksessa voi olla myös runsaasti muita koneen toimintaan vaikuttavia asetuksia, mutta yleensä edellä luettelut asetukset riittävät. Nykyisin on käytössä rinnakain IPv4ja IPv6 osoitteet. Palvelin voi jakaa molempia tai useimmin ainoistaa IPv4 osoitteita.
### DHCP- palvelin toiminta
Käynnistyessään työasema lähettää kaikille lähiverkon koneille osoitetun **DHCP Discovery** -viestin. Jos verkosta löytyy DHCP-palvelin , se vastaa viestiin **DHCP offer**- viestillä, jossa se tarjoaa koneelle IP asetuksia.  Viestin saatuaan työasema lähettää **DHCP Request**- viestin, jolla se tilaa tarjotut asetukset. Loppulisesti asetukset ovat käytettävissä, kun DHCP-palvelin vahvistaa ne **DHCP Acknowledgment**- viestillä.
Työasema saa asetukset käyttöönsävain määrääajaksi (lease time) joka vaihtelee tyyppilisesti puolesta tunnista useisiin vuorokausiin. Kun puolet määräajasta on kulunut, työasema yrittää uusia saamansa lähettämällä DHCP Request -viestin. Jos palvelin vastaa siihen **DHCP Acknowledgment**- viestillä asetusten käyttöä voidaan jatkaa. Jos palvelimen asetiksia on muutettu, se vastaa **DHCP Not Acknowledgment**- viestillä. Silloin vanhojen asetusten käyttöä ei voi enää jatkaa ja asetusten haku alkaa alusta. Näin tehdään myös palvelimelta ei saada mitään viestiä.