# Osaamisen näyttö: Ohjelmistokehittäjänä toimiminen sulautettujen järjestelmien parissa

Toteuta ESP32-mikrokontrollerilla alla kuvatun kaltainen "valvontajärjestelmä" esim. kasvihuoneeseen tai muuhun tilaan jonka lämpötilan tulisi pysyä tiettyjen raja-arvojen välissä. Voit siis ajatella servomoottorin liikkeen olevan esim. kasvihuoneen ikkunan avaava tai sulkeva liike.

Tarvitset näyttöä varten:
- ESP32
- Koekytkentälevy
- Servomoottori
- DHT11/DHT22 lämpötila- ja kosteusanturi
- 16x2 LCD Näyttö (i2c-väyläinen)

Toteuta projektistasi kytkentäkaavio (Fritzing, Wokwi tai muu sopiva työkalu). Toteuta järjestelmälle toimiva koodi ja toteuta todellinen kytkentä. Testaa järjestelmä ja ota lopuksi valokuva valmiista ja toimivasta kytkennästä. 

Alta löytyvät eri osiot summautuvat myös arvioinnissa, eli mitä enemmän osioita saat onnistuneesti tehtyä, sitä todennäköisemmin saavutat korkeamman arvosanan. Arviointi ei kuitenkaan tule puhtaasti pelkkien toteutettujen osioiden perusteella, vaan voit saada esimerkiksi koodissa tehdyistä soveltavista ratkaisuista myös ns. lisäpisteitä, vaikka joku toinen osio olisikin jäänyt puolitiehen. Vastaavasti viimeistelty kytkentäkaavio ja kytkentä on arvokkaampi arvioinnin näkökulmasta kuin nopeasti tehty vedos joka toimii, mutta on esim. epäselkeä. Kokonaisarviointi tietysti tehdään ePerusteissa määriteltyjen arviointikriteerien perusteella: https://eperusteet.opintopolku.fi/#/fi/ammatillinenperustutkinto/9816282/tutkinnonosat/9816235 

### Osio1:

DHT22(tai muu vastaava lämpötila- ja ilmankosteusanturi) mittaa ympäröivää lämpötilaa ja ilmankosteutta. Kun ympäristö saavuttaa tietyn rajalämpötilan (esim. 30 astetta celsiusta), ESP32 ohjaa servomoottorin "auki"-asentoon. Kun taas lämpötila palaa takaisin alle määritellyn raja-arvon(esim. 25 astetta celsiusta), servomoottori ohjataan takaisin kiinni.

### Osio2:

Lisää kytkentään LCD-näyttö(tai halutessasi OLED-näyttö). Näytössä tulee tulostua ensimmäiselle riville jatkuvasti teksti "Kasvihuonevalvonta". Toiselle riville tulostuu mitattu lämpötila, ja kun lämpötila saavuttaa osiossa 1 saavutetun ylä- tai alarajan, tulostaa se 5 sekunnin ajan esim. "HÄLYTYS" tai "Hälytys ohi" jonka jälkeen kakkosriville tulostuu mitattu lämpötila.

### Osio3:

Lisää kytkentään joko Joystick-ohjain tai esim. 2-3 painonappia. Kun painonappeja painetaan "ylös" tai "alas" (tai Joystickia ohjataan ylös/alas), muuttuu aiemmin määritelty lämpötilan yläraja-arvo. Eli jos laitteen käynnistyessä yläraja on 30C, niin yksi painallus ylöspäin kasvattaa arvoa aina yhdellä. Sama toiminta Joystickin kanssa. Mieti molempien kanssa kuitenkin sitä, kuinka nopeasti luku muuttuu suuremmaksi/pienemmäksi jos nappia pidetään pitkään pohjassa tai joystick osoittaa ylöspäin pitkään. Kun raja-arvoa muutetaan, se tulostuu LCD-näytölle esim. näin "MAX: 33C" esim. 1 sekunnin ajan.

### Osio4:

Lisää joystickin tai yhden ylimääräisen painonapin toimintaan vielä seuraava: Kun nappia tai joystickin painiketta painetaan, vaihtaa se muutettavaksi raja-arvoksi alarajan tai ylärajan. Tällä mahdollistat että käyttäjä voi muuttaa molempia raja-arvoja. Kun alarajaa muutetaan, tulostuu näytölle esim. "MIN: 22C". 

### Osio5:

Käyttäjän tekemät muutokset ylä- ja alarajaksi säilyvät vaikka laitteesta käytetään virrat pois. Kun laite uudelleen käynnistyy kun USB-johto tai muu virtalähde kytketään, laite osaa hakea tallennetut arvot valitsemastasi tallennuspaikasta. Näytä käytössä olevat raja-arvot näytöllä esim. 5 sekunnin ajan kun laite käynnistyy esimerkiksi näytön 2:lla rivillä "MIN: 5C MAX: 30C" 


## Tehtävän palautukset

1. **src**-kansioon toteuttamasi lähdekoodi, eli **.ino**-tiedosto ja mikäli teit enemmän koodia ylimääräisiin **.cpp** ja *.h" -tiedostoihin, palauta myös ne sinne
  - Lue kansiosta löytyvä README.md, löydät sieltä lisätietoja
2. **schematics**-kansioon Fritzingillä tai muulla sovelluksella toteutettu kytkentäkaavio ja valokuva lopullisesta kytkennästä
  - Lue kansiosta löytyvä README.md, löydät sieltä lisätietoja


# HUOM: MEGATÄRKEÄ

## Kun olet saanut näyttötyön valmiiksi ja palautettua Githubiin, kerro siitä opettajalle ja varmistakaa vielä yhdessä että Githubin **Settings-Collaborators** -näkymästä löytyy kutsu opettajan tilille. Tämän jälkeen lähetä Teams-viestinä linkki opettajalle omaan repoosi vielä kertaalleen.
