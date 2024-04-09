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

Internetissä tietokoneiden nimet ovat hierarkkisia. Täydellisesti muodestettu nimi (Fully Qualified Domain Name, FQDN) on muotoa `kone.organisaatio.verkkotyyppi`. Arkisessa käytössä jätetään vimeinen piste pois koneen nimestä. Esim. Rasekon web-palvelimen nimi olisi FQDN-muodossa `www.raseko.fi.`. Monet organisaatiot eivät kuitenkaan ylläpidä julkista (internetin näkyvää) nimipalvelua, vaan ovat ulkoistaneet sen omalle operattorilleen. Todellisuudessa Rasekon web-palvelinkaan ei ole Rasekon verkossa, vaan web-hotellin palvelimella. Sille on luotu alias.Oikea nimi on `fi -rantala.seravo.com` jolle on luotu alias, jotta kone löytyy organisaation nimellä. Nykyisin nimien merkitys Internetissa on vähentynyt, koska koneet saavutetaan pääasiassa hakukoneiden, kuten Googlen avulla. Organisaatioon sisäisessä käytössä nimipalvelinten rooli on edelleen ensiarvoisen tärkeä. Tästä syystä sisäverkossa on yleensä vähintään kaksi DNS-nimipalvelinta.
#WINS- palvelu
Suuremissa organisaatiossa saattaa ollaa useita reitittimien erottimia lähiverkkoja, joissa käytetään **NetBIOS**-nimiä. Ne ovat ei-hierarkkisia konenimiä. Tyyppillinen esimerkki voisi olla SQL Server -tietokantapalvelimen instanssinimi. `\\SERVER1\SQLEXPRESS`. Nimiä vastaavia IP-osoitteita voi tallentaan **Windows Internet Name Services**-palvelimelle. Jos sellainen on käytössä DHCP-palvelin kertoon osoittee työasemalle.  

##Reititys
Koneen paikallisessa lähiverkossa käymä liikennne perustuu fyysisiin osoitteisiin eli ns. MAC-osoitteisiin.(Media Access Control). Kun työasema haluaa muodostaa yhteyden palvelimeen selvitetään ensin, mitä IP-osoitetta palvelin käyttää. Yleensä tieto saadaan DNS-palvelimelta. Seuraavaksi selvitetaan kuuluvatko työasema ja palvelin samaan lähiverkkoon. Se tehdään vertaamalla omaa IP-osoitetta ja maskia palvalimen IP-osoitteeseen. JOs verkko-osat molemmissa osoitteissa ovat samat, milemmatkoneet kuuluvat saman lähiverkkoon ja ne voivat keskustella suotaan keskenään.
Esim. halutaan muodostaa yhteys palvelimeen `sql1.starasofr.intra`:
1. Katsotaan omista IP-asetuksista DNS-palvelimen IP-osoite ja kysytään siltä palvelimen IP-osoitetta
2. DNS-palvelin vastaa, että tietokantapalvelin löytyy IP-osoitteesta `192.168.253.63`
3. Saatua osoitetta verrataan oman osoitteeseen `192.168.253.63/24`. Siinä 24 ensimmäistä bittiä kuuluu osoitteen verkko-osaan, jolloin verkoksi tulee `192.168.253.10`eli kolme ensimmäistä pisteiden erottamaa ''oktettia'' muodostavat verkko-osan, viimeisen oktetin jäädesä koneen osoitteeksi ko. verkon sisällä. Jos oma maski (24) yhdistetään palvelimen osoiteeseen, silla on sama verkko -osa. Tästä päätellään, ettää molemmat koneet sijaitsevat samassa lähiverkossa(Local Area Network, LAN).
4. Koska koneet ovat samassa verkossa pitää selvitää MAC-osoitr.Se saadaan selville**Address Resolution Protocol** :n avulla lähettämällä ns. ARP-kysely kaikille lähiverkon koneille "192.168.196.10"kerro MAC-osoitteessi. Kone jolla  on osoite, vastaa ja kertoo oman MAC-osoitteensa tyylin "192.168.196.10" on "A0-00-5D-36-FF-D2".
5.Työasema tallentaa tämän tiedon ARP-välimuistiinsa (Windows-koneessa 4 min. ajaksi).
6. Työasema lähettää viestin tähän osoitteeseen, jonka lähiverkon kytkin välittää oikeaan kaapeliin.

### Oktetti

Oktetilla tarkoitetaan 8 bitin muodostamaa kuviota (bit pattern).  Kyseessä on binaarimuotoinen esitys, mutta koska luvuista tulee pitkiä, käytetään lyhyempiä muotoja eli kymmenjärjestelmän (desimaali) tai 16-järjestelmän lukuja(heksamaali)


|Binääri|Heksadesimaali|Desimaali
|---|---|---|
|1111 1111 |FF| 255
|0000 0000|00|0

Binääriluvut ovat 2:n potensseja,, esim. `1011 0011` luetaa oikealta vasemalle 

1x2<sup>0</sup> + 1x2<sup>1</sup>+0x2<sup>2</sup>+0x2<sup>3</sup>+1x2<sup>4</sup>+1x2<sup>5</sup>+0x2<sup>6</sup>+1x2<sup>7</sup>=179

1 +2 + 16 + 32+ 128=179.

Osoite tai peite|1.oktetti|2.oktetti|3.oktetti|4.oktetti
|---|---|---|---|---|
Desimaali osoite (dot notation) |179|123|65|100
Binääriosoite|1011 0011|0111 1011|0100 0001|0110 0100|
Binäärimaski|1111 1111 | 1111 1111 | 1111 1111|1111 1111 |0000 0000|
Desimaalimaski |255|255|255|0

