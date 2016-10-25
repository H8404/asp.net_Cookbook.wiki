#Sovelluksen speksi

##Lyhyt kuvaus

Sovellus tule olemaan aspnetillä toteutettu perus reseptikirja, joka on omaan käyttöön tarkoitettu. Sovelluksen avulla voi tallentaa reseptejä mysql tietokantaan ja reseptejä voi myös selata. Sovellukseen liitetään myös resepti API, jonka avulla voi hakea lisää reseptejä, jos omista resepteistä ei löydy sopivaa. Käytettävä API voisi olla [BigOven API](http://api2.bigoven.com/), mutta tämä on maksullinen, joten etsin vielä ilmaista vaihtoehtoa.

Sovellus pyritään toteuttamaan 3-kerros arkkitehtuurin mukaan

![3-layer](http://csharpcorner.mindcrackerinc.netdna-cdn.com/UploadFile/4d9083/create-and-implement-3-tier-architecture-in-Asp-Net/Images/3%20tier%20architecture.jpg)

##Mockup

[Löytyy täältä](https://ninjastorage.blob.core.windows.net/html/V8WZF/index.html#8066f15f-2c81-49b3-29e9-8a943330763d)

##Use Case

![Usecase](https://github.com/H8404/asp.net_Cookbook/blob/master/wikiimg/cookbook_usecase.JPG)

##Tietokanta

Mysql teitokannan hahmoittelu

![ermodel](https://github.com/H8404/asp.net_Cookbook/blob/master/wikiimg/ermodel.JPG)

##Aikataulu
| VIIKKO | AIHE | AIKA |
| ------------- |:-------------:| -----:|
| VIIKKO 43 | Suunnittelu ja tietokannan toteutus | 6h |
| VIIKKO 44 | Käyttöliittymän toteutusta ja käyttäjän autentikointi | 10h | 
| Viikko 45 | Tiedon lisääminen tietokantaan | 10h |
| VIIKKO 46 | Tiedon hakeminen tietokannasta| 10h |
| VIIKKO 47 | Tiedon hakeminen tietokannasta| 10h |
| VIIKKO 48 | API:n lisääminen sovellukseen | 6h |
| VIIKKO 49 | Viimmeistely, loppuraportti ja palautus | 6h |





