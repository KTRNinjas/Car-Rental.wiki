# A Filldb.php
* A Filldb.php felelős azért, hogy minden projektrésztvevőnél és az ügyfélnél ugyanazt az adatbázist hozza létre
* Az itt található metódusok gyűjtik össze a különböző funkciókhoz kapcsolódó CRUD műveleteket
## Metódusok
### Az InitDb($kapcsolat) metódus a Filldb belépési pontja
1. Dropolja az autokolcsonzo adatbázist
2. Újra létrehozza az autokolcsonzo adatbázist
3. Megfuttatja a TablaFelvetele($kapcsolat), Adatfelvetel($kapcsolat),Tablamegvaltoztatas($kapcsolat) metódusokat
### A TablaFelvetele($kapcsolat) futtatja meg a funkciókhoz beinclude-olt táblakészítő metódusokat
### Az Adatfelvetel($kapcsolat) futtatja meg a funkciókhoz beinclude-olt insert metódusokat
### Tablamegvaltoztatas($kapcsolat) futtatja meg a funkciókhoz beinclude-olt ALTER TABLE metódusokat

# A 


