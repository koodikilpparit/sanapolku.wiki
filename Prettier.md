# Prettier käyttöohjeet

[Prettier](https://prettier.io/docs/en/) formatoi koodin nätimpään ja helpommin luettavaan muotoon. Sen voi ottaa käyttöön suorittamalla kerran `npm install`. Formatteria voi käyttää komentorivillä `npm run format`, tai automaattisesti kun muokkauksia tallennetaan:

1. Lataa Prettier extension VSCodeen.

![kuva](https://github.com/user-attachments/assets/d2948794-a4d9-4f9b-a098-2690d5cb7027)

2. Paina `Ctrl + ,` ja hae VSCoden asetuksista `default formatter` ja aseta siihen Prettier
3. Hae asetuksista myös `format on save` ja laita päälle `Editor: Format On Save`
4. Hae `prettier config` ja laita päälle `Prettier: Require Config` sekä aseta `Prettier: Config Path` siihen pathiin missä `.prettierrc`-tiedosto on. Pathin saa näppärästi kopioitua vaikka oikeaklikkaamalla tiedostoa:

![kuva](https://github.com/user-attachments/assets/a1259056-5276-465d-b72c-c40de728eb66)

5. Testaa formatointia tekemällä muutoksia ja painamalla `Ctrl + S`

Huom! Jos asennettuna/käytössä on joku muu formatteri, niin se kannattaa disabloida! Näköjään joskus siitä voi tulla ihmeellistä sotkua, vaikka Prettier olisikin defaultina.
