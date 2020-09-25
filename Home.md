Welcome to the Sali3 wiki!

# TDD Test Driven Development

![TDD-malli](https://github.com/MikaVainio/Sali3/blob/master/Docs/Pictures/TDDkaavio.png)

## Refactoring
Testien jälkeen koodia siivottiin ja luokkien rakennetta järkeistettiin. Uusi luokkakaavio on seuraava:

![Uusi luokkakaatio](https://github.com/MikaVainio/Sali3/blob/master/Docs/Pictures/UusiLuokkaKaavio.png)

Kaavion piirtämisen jälkeen `BMI`-metodi siirretiin `Rasvaprosentti`-luokkaan staattiseksi metodiksi. `LaskeIka `-metodin nimeksi lopullisessa koodiss tuli `Ika` Sillä lasketaan rasvaprosentin laskennassa tarvittava asiakkaan ikä. Metodi on toteutettu seuraavasti:
``` C#
// Staattinen metodi iän laskemiseksi
        static public int Ika(string syntymapaiva)
        {
            
            // Määritellään kansallinen päivämäärän muoto Suomi
            CultureInfo cultureInfo = new CultureInfo("fi-FI");

            // Määritellään tarvittavat apumuuttujat ja konvertoidaan syntymäaika tekstistä päivämääräksi
            DateTime vuosinolla = new DateTime(1, 1, 1);
            DateTime spaiva = DateTime.Parse(syntymapaiva, cultureInfo);
            DateTime tanaan = DateTime.Now;

            // Lasketaan aikaero
            TimeSpan ero = tanaan - spaiva;

            // Lisätään aikaero vuoteen nolla, josta saadaan vuodet Year-ominaisuudesta, vähennetään 1 vuosi
            int ika = (vuosinolla + ero).Year - 1;

            return ika;
        }
```
Lähdekoodissa ei ole kommentteja, jotka on lisätty edelliseen koodikatkelmaan

