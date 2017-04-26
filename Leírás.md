
Egy szállítmányozó cég vezetősége pontos képet szeretne kapni az általuk végzett szállítási feladatokról.
Alábbi adatokat szeretnék látni havi bontásban:

* (a/ verzió) termékenként a szállított mennyiség és érték,
* (b/ verzió) sofőrönként a futott km-ek száma és felhasznált munkaidő (órában), 
* (c/ verzió) autónként az elhasznált üzemanyag mennyisége és értéke.

A szállított **termékekről **vezetett nyilvántartásban szerepel a termék azonosítója (num 6 jegyű), a termék megnevezése, egységára.

A **sofőrökről** az alábbi adatok állnak rendelkezésre: azonosító (num 4 jegyű), neve, személyi igazolvány száma.
A **gépkocsikról**: rendszám, típus.
Az elvégzett munkákról un. **fuvarlevelet** állítanak ki, amelyen feltüntetik a szállított termékeket (**egy fuvarlevél több termék is szerepelhet**), a gépkocsi és a sofőr adatát.  Ezen kívül az elvégzett munka dátumát, a teljesített km-eket, a munkaidő mennyiségét, a tankolt üzemanyag mennyiségét és annak egységárát. A fuvarlevelek csak akkor fogadhatók el, ha minden adat szerepel rajta és azok termékekre, sofőrre és autóra érvényes adat szerepel. A fuvarlevelek 2015.01.01 és 2017.12.31-e közöttiek lehetnek. 

Az eredményeket két féle formában szeretnék látni:
-	táblázatban view-ként
-	lista formában reportként.

Az a,b,c verzió egyikét kell kimutatni, az adatok ellenőrzése viszont mind a három törzsadatra vonatkozik.

Készítse el a törzsadatok felviteléhez szükséges view-kat.

Legyen lehetőség a fuvarlevelek rögzítésére (Header detail view – fej rekord + táblázatban a szállított termékek), és a szükséges adatok havi gyűjtésére.

Vigyen fel a rendszerbe termékenként, gépkocsinként, sofőrönként minimum 5 tételt, fuvarlevélből pedig annyit, hogy legalább 4 hónapra legyen értékelhető adat az adatbázisban.

A feladatot windows-os környezetben kell elkészíteni.

Leadási határidő: szorgalmi időszak utolsó kurzusa (2017.05.17)
