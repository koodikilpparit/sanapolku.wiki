# ESLint-käyttöohjeet

[ESLint](https://eslint.org/docs/latest/use/core-concepts/) on code linter -työkalu, jolla voidaan tarkistaa, että koodissa noudatetaan hyviä käytäntöjä. Sen voi ottaa käyttöön suorittamalla kerran `npm install`. Tarkistuksen voi manuaalisesti suorittaa komennolla `npm run lint`. Komento tarkistaa kaikki JavaScript-tiedostot ja ilmoittaa, jos niissä on ongelmia. Komennolla `npm run lint:fix` voi korjata joitakin virheitä, mutta tämä ei kykene korjaamaan kaikentyyppisiä virheitä. Sillä pystyy lisäämään esim. puuttuvat puolipisteet, mutta rakenteelliset ongelmat on korjattava manuaalisesti. Jos koodi on ok, komennot eivät tulosta mitään.

Projektin koodaussäännöt ovat tiedostossa `.eslintrc`. Niitä voidaan muokata tarvittaessa, jos esim. jokin sääntö vaikuttaa liian tiukalta tai niitä tarvitsee lisätä. Säännöistä ja mitä ne tarkistavat voi lukea lisää täältä: [https://eslint.org/docs/latest/rules/](https://eslint.org/docs/latest/rules/) Jotkin säännöt on asetettu luomaan virheen, kun taas jotkut vain antavat varoituksen.

Huom! no-unused-vars testaa, että jokaista muuttujaa aina käytetään. Jos jossain tilanteessa muuttuja jätetään tarkoituksella käyttämättä, niin errorin voi kiertää merkkaamalla muuttujan tyylillä `_event`.

Tässä projektissa on käytössä [pre-commit hook](https://typicode.github.io/husky/), jolla ESLint suoritetaan ennen jokaista committausta. Siinä tarkistetaan kaikki JavaScript-tiedostot, jotka on lisätty `git add`-komennolla. `git commit` aktivoi tarkistuksen, ja jos siinä tulee ilmi virheitä, niin commit blockataan. Tällöin virheet on korjattava ja commit tehtävä uudelleen. Jos virheitä ei löydy, tai commitissa ei ole JavaScript-tiedostoja, niin commit menee läpi. Tarkastus päästää varoitukset läpi, mutta nekin on hyvä korjata, jos mahdollista.

# TODO: Code formatter

TODO: Jonkun code formatterin ohjeet