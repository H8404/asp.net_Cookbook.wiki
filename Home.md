#Sovelluksen speksi

##Lyhyt kuvaus

Sovellus tule olemaan aspnetillä toteutettu perus reseptikirja, joka on omaan käyttöön tarkoitettu. Sovelluksen avulla voi tallentaa reseptejä mysql tietokantaan ja reseptejä voi myös selata. Sovellukseen liitetään myös resepti API, jonka avulla voi hakea lisää reseptejä, jos omista resepteistä ei löydy sopivaa. Käytettävä API voisi olla [BigOven API](http://api2.bigoven.com/), mutta tämä on maksullinen, joten etsin vielä ilmaista vaihtoehtoa.

Sovellus pyritään toteuttamaan 3-kerros arkkitehtuurin mukaan

![3-layer](https://www.google.fi/url?sa=i&rct=j&q=&esrc=s&source=images&cd=&cad=rja&uact=8&ved=0ahUKEwjC_K2ynvbPAhUtSJoKHVHVBVsQjRwIBw&url=https%3A%2F%2Fweblogs.asp.net%2Ffredriknormen%2Fusing-web-services-in-a-3-tier-architecture&psig=AFQjCNGTbrBZe4mK0oU-RyAKn1oL-LoeGw&ust=1477494545909733)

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





