## Functional Testing

| Fuctional Requirements  | Result |
| ------------- | ------------- |
| Adapter peaks suutma kuvada sisestatud veebilehel ettenähtud kohta soovituste plokki (mingi <div> täis soovitusi). Kuvatud peavad saama vähemalt toote pilt, nimi ja väärtus. Tootel klikkamine peaks viima toote leheni. | OK -  Olemas on soovituste plokk ning seal on näidatud toote pilt, nimi ja hind. Tootel klikkimine viib toote leheni |
| On vaja lahendada suhtlus eventidega, soovituste saamisega, logidega. Peab kinni püüdma eventid, mida kasutaja veebilehel teeb - kasutaja läheb toote lehele (payload toote info, kasutaja id, veebipood), kasutaja on lisanud toote lehel toote ostukorvi, kasutaja on sooritanud ostu, kasutaja teeb päringu (toote otsimine mingite märksõnade abil, (selle põhjal tahetakse edaspidi soovitusi teha)). Need sündmused peaksid jõudma API endpointidesse. | NOK - Toote otsimine, toote lisamine ostukorvi nii sisselogitud kasutajana kui ka külaliskasutajana on näha logi failis. Ostu sooritamisest, aga ei jäänud märget logisse. API endpointidele ligipääs puudub. 

## Non-Functional Testing

### Usability testing
1. Go to https://github.com/karljaats/atom-ui-beyondQL
1. Look at ReadMe and try to install the application
1. After installation open atom and try to open a Beyond file in the IDE
1. Delete the file in the IDE
1. Make a new Beyond file
1. Code in Beyond
1. Rename the file

| Person nr.  | Notes |
| ------------- | ------------- |
| 1 | In the ReadMe file should be a link from where I could install Atom itself. |
| 2 | There should be a bit more details how to install the Atom package. Didn't know that have to save file with .beyond extension, maybe state it somewhere in the ReadME. |
| 3 | Everything was understandable. |
| 4 | There should be a bit more details how to install the Atom package. |
| 5 | Creating beyond file was confusing, because I didn't know that in order to get the grammar syntax I have to save it with .beyond extension |