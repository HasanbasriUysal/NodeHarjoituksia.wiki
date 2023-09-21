# Datan valmistelu
Joskus joudutaan muokkaamaan dataa sopivaan muotoon, jotta se voidaan järkevästi tallentaa tietokantaan. Eräs yleisimmistä muodoista on **CSV** '(Comma Separated Values). Ongelmana tässä tiedostomuodossa on eri maissa käytössä olevat desimaalierottimet. Suomessa ja Brasiliassa käytetään desimaalipilkkua, jolloin sarakkeiden välisenä erottimena ei voi käyttää pilkkua `,` vaan sen tilalla on puolipista `;` SQL-kielessä taas käytetään desimaalierottimena pistettä. Tästä syystä joudutaan usein tekemään korvauksia, joiden suorittamiseen Excel tai muu taulukkolaskentasovellus on erinomainen työkalu. Lisäksi saatetaan joutua muokkaamaan päivämäärä-ja kellonaikamuotoja. Suomessa käytetään tuntien, minuuttien ja sekuntien välillä pistettä `.` ja useimmissa muissa maissa kaksoispistettä `:` Seuraavassa Excel-ohjelmassa tehtyjä muunnoksia:

![Screenshot 2023-09-21 154055](https://github.com/HasanbasriUysal/NodeHarjoituksia/assets/122529625/eae96f2d-06b1-4363-87fc-8933340a2ce5)

Kuvien laskentataulukoissa alkuperäinen päivämäärä on ollut muotoa `2023-09-20 10:30:00` Se on jaettu päivämääräksi ja kellonajaksi **Tiedot**-työkaluryhmän **Teksti sarakkeisiin**-toiminnolla välilyönnin kohdalta. Tässä yhteydessä on tärkeää, että luotavien sarakkeiden tietotyypiksi määritellään teksti, ei yleinen. 

![Screenshot 2023-09-21 154252](https://github.com/HasanbasriUysal/NodeHarjoituksia/assets/122529625/2325b1e5-772a-4af6-904b-91010925e684)

Tämän jälkeen sarakkeet yhdistetään katenointioperaattorilla `&` aikaleimaksi, jossa on `T` päivän ja kellonajan välissä ja `Z` UTC-ajan tunnisteena. Uusi muoto on `2023-09-20T10:30:00Z`Desimaalipilkku on vaihdettu desimaalipisteeksi `VAIHDA()` funktion avulla. Muunnosten jälkeen tiedot on kopioitu ja liitetty arvoina toiseen laskentataulukkon, joka tallenetaan sarkainerotelluksi tekstitiedostoksi.

> ⚠️ Useimmissa ohjelmointikielissä merkkijonoja voi katenoida `+`-operaattorilla. Excelissä tämä operaattori on varattu pelkästään numeeriseen yhteenlaskuun. `&`-operaattorilla yhdistetään yhdistetään merkkijonoja Excelissä, mutta ohjelmointikielissä se on loogisen ja operaation operaattorimerkki.