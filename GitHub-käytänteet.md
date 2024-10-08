## Koodien hakeminen omalle koneelle 

Koodien hakeminen onnistuu esim. komennolla 

git clone repo-linkki sanapolku 

Siirry komennon luomaan kansioon 

cd sanapolku 

## Tiketin (eli issuen) toteutus 

Siirrä tiketti In Progress-vaiheelle ja luo main haarasta oma haara tiketin muutoksia varten. Luo uusi haara avaamalla tiketti ja painamalla oikealta reunalta Create a branch. Branch namea ei tarvitse vaihtaa. 

Hae uusi haara reposta omalle koneelle ja siirry haaralle komennolla 

git checkout haaran-nimi 

Puske muutokset järkevinä kokonaisuuksina GitHubiin seuraavien vaiheiden mukaisesti 

* git add tiedoston-nimi 
* git commit -m #tiketin-numero Kuvaus muutoksista (esim. #12345 Korjattu bugi jeejee) 
* git push origin Haaran-nimi 

Kun toteutus on valmis, luodaan tiketistä pull request (PR). Tämä onnistuu siirtymällä Pull requests sivulle tai heti muutoksien puskemisen jälkeen repon etusivulta. 
* Lisää kuvaava otsikko ja lyhyt kuvaus mitä muutoksia tiketillä on tehty ja mitä muita mahdollisia huomionarvoisia asioita siihen liittyy. Linkkaa tiketti mukaan kuvaukseen (Closes #tiketin-numero). 
* Merkkaa itsesi Assignee kohtaan ja katselmoijaksi joku toinen tiimiläinen 
* Tsekkaa, että tiketti, jonka PR toteuttaa, on linkattuna Development kohdassa 
* Varmista, että kuvassa näkyvässä valikossa on valittuna Squash and merge
![image](https://github.com/user-attachments/assets/1006c8c3-5345-40ba-9dfb-9b246fc57fe4)
* Siirrä tiketti In Review-vaiheelle 
* PR mergetään vasta kun muutokset ja mahdolliset korjaukset on hyväksytty sekä putket ajautuvat onnistuneesti. Assignee hoitaa mergeämisen. 
* Kun PR on mergetty, tiketin pitäisi siirtyä automaattisesti Done-vaiheelle 

## Käytänteet tikettien ja Issue boardin kanssa 

### Tikettien luonti ja niiden käsittely 

Tiketille annetaan lyhyt ja kuvaava nimi. Tiketin kuvaukseen kirjoitetaan kaikki oleellinen info toteutusta varten ja sitä kannattaa omatoimisesti myös täydentää jälkikäteen tarvittaessa. Myöhemmin huomionarvoisia asioita voi myös kirjata ylös tiketin kommenteissa. 

Tiketille lisätään sitä kuvaavat labelit. Tiketille lisätään Assignee, sitten kun työnjako on sovittu. Tiketille voi luoda Child itemejä tarvittaessa. 

### Issue boards 

Projektilta löytyy erilaisia tauluja. Tärkeimmät ovat Current sprint ja Backlog, mutta tarjolla on myös Team capacity ja My items taulut.

#### Current sprint

Sisältää kuluvalla sprintillä toteutettavia tikettejä ja koostuu neljästä eri vaiheesta 

* Todo (Suunniteltu tiketti sprintille, ei vielä kehityksessä) 
* In Progress (Tiketti kehityksessä) 
* In Review (Tiketti katselmoitavana) 
* Done (Tiketin muutokset löytyvät main haaralta/työ on valmis) 

Tikettien etenemistä sprintin aikana seurataan tämän boardin avulla. 

Jos sprintin lopuksi kaikkia suunniteltuja tikettejä ei saada valmiiksi, lisätään ne seuraavalle sprintille. 

#### Backlog 

Sisältää suunnitellun tikettilistan kaikista tulevista sprinteistä. 
