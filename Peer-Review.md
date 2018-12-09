## Peer Review to [JavaScript Adapter](https://github.com/stacc-dasso/Javascript-Adapter)
### Code Review
Kood on struktureeritud. Erinevat tüüpi failid jaoks on tehtud oma kasutad. Sama failitüübiga failid on üheskaustas ning pole segamini. Kood on kergesti loetav ja failid kiiresti leitavad. Kood on üleüldiselt arusaadav, muutujad on nimetatud nii, et on aru saada millega on tegu. 
Failis request.js on koodis väljakirjutatud parool, kuid parem oleks kui see oleks näiteks suvaliselt genereeritud, sest kuigi on tegu testkasutajaga võib see kujutada ohtu tulevikus.
Testid on kirjutatud loetavalt ja arusaadavalt ning nende kood on kompaktne.
### Installation test
Kõik on rakenduse käivitamiseks vajalik on välja toodud nende Readme failis. Seega oli rakenduse käivitamine väga lihtne. Selleks, et rakendust käivitada tuli lihtsalt klikkida nende Readme failis olevatele linkidele.
### Acceptance test
Funktsionaalsed nõuded on sõna-sõnalt võetud projekti repost

| Funktsionaalsed nõuded  | Tulemus |
| ------------- | ------------- |
| Adapter peaks suutma kuvada sisestatud veebilehel ettenähtud kohta soovituste plokki (mingi <div> täis soovitusi). Kuvatud peavad saama vähemalt toote pilt, nimi ja väärtus. Tootel klikkamine peaks viima toote leheni. | OK -  Olemas on soovituste plokk ning seal on näidatud toote pilt, nimi ja hind. Tootel klikkimine viib toote leheni |
| On vaja lahendada suhtlus eventidega, soovituste saamisega, logidega. Peab kinni püüdma eventid, mida kasutaja veebilehel teeb - kasutaja läheb toote lehele (payload toote info, kasutaja id, veebipood), kasutaja on lisanud toote lehel toote ostukorvi, kasutaja on sooritanud ostu, kasutaja teeb päringu (toote otsimine mingite märksõnade abil, (selle põhjal tahetakse edaspidi soovitusi teha)). Need sündmused peaksid jõudma API endpointidesse. | NOK - Toote otsimine, toote lisamine ostukorvi nii sisselogitud kasutajana kui ka külaliskasutajana on näha logi failis. Ostu sooritamisest, aga ei jäänud märget logisse. API endpointidele ligipääs puudub. 

Rohkem funktsionaalsusi ei olnud võimalik testida, sest see hõlmas backendi ja API-d, millele meil puudus juurdepääs. Küll aga leidsime sellise juhtumi:
Otsisime “pluus” siis “sunglasses”, kuid logisse tuli “pluus” kaks korda.  
![](https://lh5.googleusercontent.com/f7XiCV7km4MthIpTJWSbadH39ZEpBVhzir2Tm7dLX7zex0OhJyB9Y6uUQo87JppfiTv-YsGKm-nqTzOJIsxp=w1920-h868-rw)

## Response to Peer Review
Peer Review is [here](https://github.com/timotoots/laastutabloo/wiki/Peer-Review)
### Response to code review
It's a good point that we should make it clear which parts of java code are important for our project. We will write some kind of documentation to others, so it would be easier to understand what parts of code are necessary for Beyond and which parts of code still have unneccesary code snippets regarding to our project.

### Response to installation
If our client thinks the same way as the reviewers, then we will add short description why each package is necessary and what it does.

### Response to acceptance test
UC1 really doesn't work because it's related to server and at the moment we've agreed with the client that server is out of our projects scope.  
Also UC24 & UC25 aren't implemented yet.  
It seems to be that our release notes are a bit difficult to understand or the team has misunderstood our scope, release notes and issues. So we will look over of those and try to make sure that everyone understands them in a same way.