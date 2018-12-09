## Functional Testing

| Fuctional Requirements  | Result |
| ------------- | ------------- |
| Adapter peaks suutma kuvada sisestatud veebilehel ettenähtud kohta soovituste plokki (mingi <div> täis soovitusi). Kuvatud peavad saama vähemalt toote pilt, nimi ja väärtus. Tootel klikkamine peaks viima toote leheni. | OK -  Olemas on soovituste plokk ning seal on näidatud toote pilt, nimi ja hind. Tootel klikkimine viib toote leheni |
| On vaja lahendada suhtlus eventidega, soovituste saamisega, logidega. Peab kinni püüdma eventid, mida kasutaja veebilehel teeb - kasutaja läheb toote lehele (payload toote info, kasutaja id, veebipood), kasutaja on lisanud toote lehel toote ostukorvi, kasutaja on sooritanud ostu, kasutaja teeb päringu (toote otsimine mingite märksõnade abil, (selle põhjal tahetakse edaspidi soovitusi teha)). Need sündmused peaksid jõudma API endpointidesse. | NOK - Toote otsimine, toote lisamine ostukorvi nii sisselogitud kasutajana kui ka külaliskasutajana on näha logi failis. Ostu sooritamisest, aga ei jäänud märget logisse. API endpointidele ligipääs puudub. 

## Non-Functional Testing

### Usability testing
1. Go to https://github.com/karljaats/atom-ui-beyondQL
1. Look at ReadMe and try to install the application
1. After installation open atom and try to open a Beyond file
1. Delete the file in the IDE
1. Make a new Beyond file
1. Code in Beyond
1. Rename the file

| Funktsionaalsed nõuded  | Tulemus |
| ------------- | ------------- |
| Adapter peaks suutma kuvada sisestatud veebilehel ettenähtud kohta soovituste plokki (mingi <div> täis soovitusi). Kuvatud peavad saama vähemalt toote pilt, nimi ja väärtus. Tootel klikkamine peaks viima toote leheni. | OK -  Olemas on soovituste plokk ning seal on näidatud toote pilt, nimi ja hind. Tootel klikkimine viib toote leheni |
| On vaja lahendada suhtlus eventidega, soovituste saamisega, logidega. Peab kinni püüdma eventid, mida kasutaja veebilehel teeb - kasutaja läheb toote lehele (payload toote info, kasutaja id, veebipood), kasutaja on lisanud toote lehel toote ostukorvi, kasutaja on sooritanud ostu, kasutaja teeb päringu (toote otsimine mingite märksõnade abil, (selle põhjal tahetakse edaspidi soovitusi teha)). Need sündmused peaksid jõudma API endpointidesse. | NOK - Toote otsimine, toote lisamine ostukorvi nii sisselogitud kasutajana kui ka külaliskasutajana on näha logi failis. Ostu sooritamisest, aga ei jäänud märget logisse. API endpointidele ligipääs puudub. 