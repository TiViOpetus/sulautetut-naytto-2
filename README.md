# Osaamisen näyttö: Ohjelmistokehittäjänä toimiminen sulautettujen järjestelmien parissa

Toteuta ESP32-mikrokontrollerilla kuivauskaapin tai muun vastaavan tilan olosuhteita valvova ja ilmanvaihtoa ohjaava järjestelmä.

Voit ajatella servomoottorin liikuttavan esimerkiksi kuivauskaapin ilmanvaihtoluukkua. Järjestelmän tehtävänä on seurata kaapin lämpötilaa ja ilmankosteutta sekä ohjata ilmanvaihtoa mittaustulosten perusteella.

Järjestelmän käyttäjä pystyy muuttamaan haluttuja raja-arvoja laitteen painikkeilla tai joystickilla. Käyttäjän tekemät muutokset tallennetaan pysyvästi, jotta ne säilyvät myös laitteen uudelleenkäynnistyksen jälkeen.

Tarvitset näyttöä varten:
- ESP32
- Koekytkentälevy
- Servomoottori
- DHT11/DHT22 lämpötila- ja kosteusanturi
- 16x2 LCD Näyttö (i2c-väyläinen)

Toteuta projektistasi kytkentäkaavio (Fritzing, Wokwi tai muu sopiva työkalu). Toteuta järjestelmälle toimiva koodi ja toteuta todellinen kytkentä. Testaa järjestelmä ja ota lopuksi valokuva valmiista ja toimivasta kytkennästä. 

Alta löytyvät eri osiot summautuvat myös arvioinnissa, eli mitä enemmän osioita saat onnistuneesti tehtyä, sitä todennäköisemmin saavutat korkeamman arvosanan. Arviointi ei kuitenkaan tule puhtaasti pelkkien toteutettujen osioiden perusteella, vaan voit saada esimerkiksi koodissa tehdyistä soveltavista ratkaisuista myös ns. lisäpisteitä, vaikka joku toinen osio olisikin jäänyt puolitiehen. Vastaavasti viimeistelty kytkentäkaavio ja kytkentä on arvokkaampi arvioinnin näkökulmasta kuin nopeasti tehty vedos joka toimii, mutta on esim. epäselkeä. Kokonaisarviointi tietysti tehdään ePerusteissa määriteltyjen arviointikriteerien perusteella: https://eperusteet.opintopolku.fi/#/fi/ammatillinenperustutkinto/9816282/tutkinnonosat/9816235 

### Osio1:

DHT22(tai muu vastaava lämpötila- ja ilmankosteusanturi) mittaa ympäröivää lämpötilaa ja ilmankosteutta. Kun ilmankosteus nousee yli 70 %, servomoottori avaa ilmanvaihtoluukun. Vastaavasti kun ilmankosteus laskee alle 60 %, sulkee servo ilmanvaihtoluukun jos se on auki. Huomioi, että järjestelmässä on kaksi erillistä raja-arvoa(MIN ja MAX). Tämä estää servomoottoria jatkuvasti liikkumasta edestakaisin, jos ilmankosteus vaihtelee asetetun raja-arvon läheisyydessä. 

### Osio2:

Lisää kytkentään LCD-näyttö(tai halutessasi OLED-näyttö). Näytön ensimmäisellä rivillä tulee näkyä mitattu lämpötila ja toisella rivillä mitattu ilmankosteus. Ilmankosteuden perässä täytyy tulostua myös teksti AUKI/KIINNI sen mukaan onko kaapin tuuletusluukku auki vai kiinni. Eli:

```
Lampo: 26.5 C
Kosteus: 67% KIINNI
```

Kun ilmanvaihto käynnistyy, näytöllä tulee näkyä tästä ilmoitus 3-5 sekunnin ajan. Esimerkiksi:

```
ILMANVAIHTO 
AKTIIVINEN
```

Tämän jälkeen näyttö palautuu takaisin mittaustietojen ja luukun tilan esittämiseen.

### Osio3:

Lisää järjestelmään painonapit tai joystick, joiden avulla käyttäjä voi muuttaa ilmanvaihdon toimintaan vaikuttavia kosteusrajoja ja toteuta vähintään seuraavat toiminnot:

- Ylös-painikkeella(tai joystick-ylös) nostetaan kosteuden ylärajaa
- Alas-painikkeella(tai joystick-alas) lasketaan kosteuden ylärajaa
- Yksi painallus muuttaa arvoa esimerkiksi yhdellä prosenttiyksiköllä

Huomioi myös painikkeen pitkä painallus. Mieti, kuinka toteutat sen, ettei arvo muutu liian nopeasti tai liian hitaasti. Kun käyttäjä muuttaa arvoa, näytöllä tulee näkyä uusi asetus esimerkiksi kahden sekunnin ajan. Esimerkiksi:

```
KOSTEUSRAJA
MAX: 75 %
```

Esimerkiksi:

### Osio4:

Lisää käyttäjän mahdollisuuksiin myös lämpötilan ylärajan muuttaminen. Toteuta painikkeella tai joystickin painikkeella toiminto, jolla käyttäjä voi vaihtaa muutettavaa asetusta kosteuden ylärajan ja lämpötilan ylärajan välillä.

Esimerkiksi:

- Ensimmäisellä asetuksella muutetaan kosteuden ylärajaa
- Toisella asetuksella muutetaan lämpötilan ylärajaa

Kun lämpötila ylittää asetetun ylärajan, järjestelmän tulee avata ilmanvaihtoluukku lämpötilasta riippumatta. Ilmanvaihtoluukku pysyy auki, kunnes lämpötila laskee riittävästi asetetun raja-arvon alapuolelle.

Esimerkiksi:

Lämpötilan yläraja on 35 °C.
Kun lämpötila nousee yli 35 °C, luukku avataan.
Kun lämpötila laskee alle 32 °C, luukun ohjaus palautuu normaaliin kosteuden perusteella tapahtuvaan toimintaan.
Näin järjestelmässä on kaksi erillistä ohjaustarvetta, jotka voivat vaikuttaa samaan servomoottoriin.

Kun käyttäjä muuttaa lämpötilan ylärajaa, näytöllä tulee näkyä esimerkiksi:

```
LAMPOTILAHALYTYS
MAX: 35 C
```
HUOMAA tässä osiossa että sinun täytyy toteuttaa tässä myös servon ohjaus mikäli lämpötilan yläraja saavutetaan ja se on huomioitava niin ettei kosteuden alarajan saavuttaminen vielä palauta tuuletusta kiinni, mikäli lämpötila on yli raja-arvon.

### Osio5:

Toteuta järjestelmään käyttäjän muuttamien raja-arvojen tallentaminen, eli tutki millä tavalla voisit tallentaa laitteella ilmankosteuden ja lämpötilan raja-arvot niin että ne pysyvät tallessa myös silloin kun laitteesta käytetään virrat pois ja/tai USB-johto irroitetaan. Tallenna ainakin toinen edellisten osioiden raja-arvoista.

Kun laitteesi käynnistyy, näytä 3-5 sekunnin ajan ruudulla mitkä asetetut raja-arvot ovat. Eli esim:

```
PALAUTETTU
KOST: 75% LAMP: 35C
```

## Tehtävän palautukset

1. **src**-kansioon toteuttamasi lähdekoodi, eli **.ino**-tiedosto ja mikäli teit enemmän koodia ylimääräisiin **.cpp** ja *.h" -tiedostoihin, palauta myös ne sinne
  - Lue kansiosta löytyvä README.md, löydät sieltä lisätietoja
2. **schematics**-kansioon Fritzingillä, Wokwilla tai muulla sovelluksella toteutettu kytkentäkaavio ja valokuva lopullisesta kytkennästä
  - Lue kansiosta löytyvä README.md, löydät sieltä lisätietoja


# HUOM: MEGATÄRKEÄ

## Kun olet saanut näyttötyön valmiiksi ja palautettua Githubiin, kerro siitä opettajalle ja varmistakaa vielä yhdessä että Githubin **Settings-Collaborators** -näkymästä löytyy kutsu opettajan tilille. Tämän jälkeen lähetä Teams-viestinä linkki opettajalle omaan repoosi vielä kertaalleen.
