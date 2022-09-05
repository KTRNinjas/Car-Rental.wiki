Az egyedi autók az autókölcsönzőben elérhető konkrét kocsik.

# Adatbázis szerkezet
## A Cars Tábla mezői

* id
* Rendszám: Varchar mező, ahol a kocsi rendszáma szerepel
* Alvázszám: Varchar mező, ahol a kocsi alvázszáma szerepel szerepel
* hajtaslanc_id: unsigned int mező,  Hajtáslánc táblában található hajtáslánc id-ja
* valtotipus_id: unsigned int mező, a Váltótípus táblában található váltótípus id-ja
* Evjarat: int mező, az autó gyártási éve
* teljesitmeny: int mező: Az autó teljesítménye kW-ban
* Biztositasi_dij: int mező, az autó éves biztosítási díja
* km: int mező, a kilométeróra állás
* Forgalmi_megujitasanak_ideje: date mező, mikor jár le az autó forgalmija
* Autotipus_id: unsigned int mező,  az Autótípus táblában található autótípus id-ja
* Kivezetve: nullable date mező: Az autó eladásának/szanálásának dátuma

### Kapcsolatok

* A Cars tábla az adatbázisban a Hajtáslánc táblával egy a többhöz kapcsolatban áll, azaz egy autóhoz egy hajtáslánc tartozhat, de több autó tartozhat egy hajtáslánchoz. Az idegen kulcs a cars táblán található hajtaslanc_id.
* A Cars tábla az adatbázisban a Váltótípus táblával egy a többhöz kapcsolatban áll, azaz egy autóhoz egy váltótípus tartozhat, de több autó tartozhat egy váltótípushoz.Az idegen kulcs a cars táblán található valtotipus_id.
* A Cars tábla az adatbázisban az Autótipus táblával egy a többhöz kapcsolatban áll, azaz egy autóhoz egy Autótípus tartozhat, de több autó tartozhat egy Autótípushoztípushoz.Az idegen kulcs a cars táblán található Autotipus_id.
* Az Autotipus tábla update-elése és deletelése esetén a car tábla automatikusan updatelődik/deletelődik, cascade kapcsolatban vannak.
* A Cars tábla az adatbázisban a car-image táblával egy a többhöz kapcsolatban áll, azaz egy autóhoz több kép is tartozhat. Az idegen kulcs a car-image tábla car_id mezőjében található. A cars tábla update-elése vagy deletelése esetén a car-image tábla automatikusan updatelődik, vagy törlődik.

# Egyedi autó funkciók
## Egyedi autó felvétele/módosítása/törlése
Az Autofelvetel honlapon lehetséges egyedi autókat felvenni, módosítani, vagy törölni
### Az Autofelvetel honlap
Az autófelvétel honlap listázza ki az adatbázisban található, még nem kivezetett autókat. Az autó összes tulajdonsága szerkeszthető input mezőkben van letárolva, amihez egyedi form tartozik. A mentés gomb megnyomására a tulajdonságok módosíthatóak, a törlés gomb megnyomásával az autó törlhető az adatbázisból.<br>
![kép](https://user-images.githubusercontent.com/109238551/185793041-e5958dd9-4b91-4084-af12-afce13666ad9.png)
<br> A hajtáslánc, a váltótípus, és az autótípus legördülő listák segítségével tölthető ki. Mindegyik legördülő tartalmaz egy Válasszon típust opciót, amire az autó nem frissíthető.<br><br>
Az autótípus legördülő tartalmaz egy "Új autótípus felvétele" opciót, amire kattintva az Autotipusfelvevo honlapra jutunk el.<br><br>
Az Autofelvetel honlap alján található mezők kitöltésével és az "Új autó felvétele" gomb megnyomásával új autó vehető fel az adatbázisba.<br><br>
A módosítás, törlés, és felvétel gombok megnyomása esetén a honlap végigmegy egy Post-Redirect-Get cikluson, ezért rögtön frissül, a módosult adatok azonnal láthatóakká válnak, amennyiben a módosítás sikeres volt.
<br><br>&emsp;**_Elfogadási tesztek_**
* AutofelvevoCest.test_insert_testcar(): 
1. Ellenőrzi, hogy a Filldb-ben felvett tesztautók összes adata látható e a honlapon
2. Beilleszt egy új tesztautót az adatbázisba tesztparaméterekkel és ellenőrzi, hogy frissítés után a tesztautó paraméterei megjelennek e a honlapon
3. Egyenként megváltoztatja a tesztautó összes mezőjét, és ellenőrzi, hogy a módosítások frissítés után láthatóak e a honlapon
4. Törli a tesztautót, és ellenőrzi, hogy az utolsó autó a honalpon ne a tesztautó legyen
### A Car Controller
* A  car_controller initCarController() metódusa hívja meg a car_service getAllCarsService() metódusát, ami az összes az adatbázisban találtható még nem kivezetett autóval tér vissza. Ezeket az autókat tartalmazó cars tömböt befejti egy globális változóba
* A makeHeader() metódus kinyomtatja a grid fölötti fejlécet
![kép](https://user-images.githubusercontent.com/109238551/185794433-563791d6-c831-40ef-a30e-66720b340bd7.png)
* A printCarsInDB() metódus kiszedi a $GLOBALS-ból a cars tömböt, és a tömb minden egyes eleméhez printel egy formot.<br><br>A legelső sorhoz meghívja a makeHeader metódust, hogy a header ugyanakkora legyen, mint az alatta elhelyezkedő inputok<br><br> A formon belül nyomtat egy rejtett mezőt, ami az autó id-jét fogja tartalmazni CarID névvel, illetve az összes input mező value-jának beállítja a cars tömbben található értéket.<br><br>A hajtáslánc legördülő kinyomtatásához meghívja a getAllHajtaslancController(hajtaslancInput) metódust a cars tömbben szereplő hajtásláncértékkel<br><br>A váltótípus legördülő kinyomtatásához meghívja a getAllValtotipusController(valtotipusInput) metódust a cars tömbben szereplő váltótípusértékkel<br><br>Az autótípus legördülő kinyomtatásához meghívja a getAllAutotipusController($marka) metódust a cars tömbben szereplő autótípus márkával<br><br>Végül printel egy "Mentés" (name=updateCar) és "Törlés"(name=deleteCar) nevű gombot, amivel a nyomtatott form beküldhető. Mivel jelenleg az inputok egy 12-es gridben helyezkednek el, ezért meghívja a printSomeGridItems() metódust is, ami azért szükséges, hogy a két gomb ne elcsúszva jelenjen meg az Autofelvetel honlapon.
* A printSomeGrids() metódus nyomtat 9 grid-itemet a mentés és törlés gombok után, hogy azok az inputmezők alatt helyezkedjenek el
* A getAllHajtaslancController($hajtaslancInput = null) metódus meghívja a car_service getAllHajtaslancService() metódusát, ami egy az összes hajtáslánc értéket tartalmazó tömbbel tér vissza<br><br> Ezután a metódus végigiterál a hajtaslanc tömbön, és option tageket printel.<br><br> amennyiben az aktuális érték megegyezik a hajtaslancInput paraméter értékével, akkor az option tagbe egy selected attribútumot rak.
* A getAllValtotipusController($valtotipusInput = null) metódus meghívja a car_service getAllValtotipusService() metódusát, ami egy az összes váltótípus értéket tartalmazó tömbbel tér vissza<br><br> Ezután a metódus végigiterál a valtotipus tömbön, és option tageket printel.<br><br> amennyiben az aktuális érték megegyezik a valtotipusInput paraméter értékével, akkor az option tagbe egy selected attribútumot rak.
* A getAllAutoTipusController($marka = null) metódus meghívja a car_service getAllAutotipusService() metódusát, ami egy az összes autótípus értéket tartalmazó tömbbel tér vissza<br><br> Ezután a metódus végigiterál az autotipus tömbön, és option tageket printel.<br><br> amennyiben az aktuális érték megegyezik a marka paraméter értékével, akkor az option tagbe egy selected attribútumot rak.
* Az insertCarController() figyeli, hogy az Autofelvetel honlapon megnyomták e az insertCar (Új autó felvétele) gombot.<br><br> Ha igen, akkor kiszedi a $_POST tömbből az összes beküldött inputot, majd meghívja a car_resvice insertCarService($rendszam, $alvazszam, $hajtaslanc_id, $valtotipus_id, $evjarat, $teljesitmeny, $biztositasi_dij, $kilometer, $forgalmi, $autotipus_id); metódusát. Végül a header() segítségével ráfrissít a honlapra, ezáltal a $_POST paraméterek eltűnnek, és az oldalon megjelenik a letárolt autó. 
* Az updateCarController() figyeli, hogy megnyomták e az updateCar gombot. Ha igen, akkor kiszedi a $_POST-ból az összes input value-ját és a CarID rejtett input value-ját, majd ezekkel meghívja a car_service updateCarService($rendszam, $alvazszam, $autotipus_id, $hajtaslanc_id, $valtotipus_id, $evjarat, $teljesitmeny, $biztositas, $kilometer, $forgalmi, $kivezetve, $carID) metódusát. Végül egy header('Location: /Autofelvetel', true, 303); utasítással frissíti a honlapot, ezáltal eltűntetve a $_POST paramétereket és megmutatja a frissített értékeket az Autofelvetel honlapon.
* A deleteCarController() figyeli, hogy a honlapon megnyomták a deleteCar(Törlés) gombot. Ha igen, akkor elkéri a $_POST-tól a carID paraméter, majd meghívja a car_service deleteCarService($carID) metódusát. Végül a header() metódussal ráfrissít az oldalra, ahonnét az autó törlődött
### A Car Service
* A getAllCarsService() metódus meghívja a car_dao getAllCars() metódusát, és az eredménnyel tér vissza.
* A getAllHajtaslancService() metódus meghívja a car_dao getAllHajtaslancDAO() metódusát, és az eredménnyel tér vissza.
* A getAllValtotipusService() metódus meghívja a car_dao getAllValtotipusDAO() metódusát, és az eredménnyel tér vissza.
* A getAllAutoTipusService() metódus meghívja a car_dao getAllAutoTipusDAO() metódusát, és az eredménnyel tér vissza.
* Az insertCarService($rendszam,$alvazszam,$hajtaslanc_id,$valtotipus_id,$evjarat,$teljesitmeny,$biztositasi_dij,$kilometer,$forgalmi,$autotipus_id) metódus meghívja a car_dao insertCarDAO($rendszam,$alvazszam,$hajtaslanc_id,$valtotipus_id,$evjarat,$teljesitmeny,$biztositasi_dij,$kilometer,$forgalmi,$autotipus_id) metódusát, és az eredménnyel tér vissza.
* Az updateCarService($rendszam, $alvazszam,$autotipus_id,$hajtaslanc_id,$valtotipus_id,$evjarat,$teljesitmeny,$biztositas,$kilometer,$forgalmi,$kivezetve,$carID)  metódus meghívja a car_dao updateCarDAO($rendszam, $alvazszam,$autotipus_id,$hajtaslanc_id,$valtotipus_id,$evjarat,$teljesitmeny,$biztositas,$kilometer,$forgalmi,$kivezetve,$carID) metódusát.
* A deleteCarService($carID) meghívja a car_dao deleteCarDAO($carID) metódusát
### A Car DAO
* A getAllCars() metódus indít egy lekérdezést a cars adatbázis felé, és lekéri az összes olyan autó id-jét, rendszámát, alvázszámát, évjáratát, teljesítményét, biztosítási díját, forgalmi lejárati idejét és kivezetve dátumát, amiknek a kivezetve dátuma a mai napnál kisebb. Emellett  belső lekérdezésekkel lekérdezi az autó autótípusának márkáját és típusát, az autó hajtásláncának nevét és váltótípusának nevét.<br><br> A lekérdezett autótípusok márkáját és típusát eztán összekonkatenálja, és a többi lekért adattal együtt befejti egy cars nevű számmal indexelt tömbbe, amivel visszatér
* A getAllAutoTipusDAO() lekérdezi az összes adatbázisban szereplő autótípust, az eredményeket befejti egy autotipusok nevű számmal indexelt tömbbe, amivel visszatér.
* A getAllAutoTipusDAO() lekérdezi az összes adatbázisban szereplő autótípust, az eredményeket befejti egy autotipusok nevű számmal indexelt tömbbe, amivel visszatér.
* A getAllHajtaslancDAO() lekérdezi az összes adatbázisban szereplő hajtásláncot, az eredményeket befejti egy hajtaslancok nevű számmal indexelt tömbbe, amivel visszatér.
* A getAllValtotipusDAO() lekérdezi az összes adatbázisban szereplő váltótípust, az eredményeket befejti egy véatotipusok nevű számmal indexelt tömbbe, amivel visszatér.
* Az insertCarDAO($rendszam, $alvazszam, $hajtaslanc_id, $valtotipus_id, $evjarat, $teljesitmeny, $biztositasi_dij, $kilometer, $forgalmi, $autotipus_id) beilleszti a paraméterlista alapján az autót az adatbázisba, és a $ok nevű booleannal visszatér, ami megmondja, hogy az adatbázisművelet sikeres volt e
* Az  updateCarDAO($rendszam, $alvazszam, $autotipus_id, $hajtaslanc_id, $valtotipus_id, $evjarat, $teljesitmeny, $biztositas, $kilometer, $forgalmi, $kivezetve, $carID) a paraméterlista alapján módosítja a $carId id-jű autót az adatbázisban, és a $ok nevű booleannal visszatér, ami megmondja, hogy az adatbázisművelet sikeres volt e
* A deleteCarDAO($carID) a $carID id alapján törli az adott autót az adatbázisból, és a $ok nevű booleannal visszatér, ami megmondja, hogy az adatbázisművelet sikeres volt e
<br><br>&emsp;**_Adatbázis integrációs tesztek_**
* test_if_getAllCars_gets_All_Cars(): Ellenőrzi, hogy a car_dao getAllCars() metódusát meghívva a car dao a bent szereplő paraméterekkel rendelkező kocsikkal tér e vissza
* test_if_getAllAutotipusDao_gets_All_Autotipus(): Ellenőrzi, hogy a getAllAutotipusDao() metódust meghívva a filldb által betöltött összes autótípus márkájával és fajtájával tér e vissza
* test_if_getAllHajtaslancDao_gets_All_Hajtaslanc(): Ellenőrzi, hogy a getAllHajtaslancDao() metódust meghívva a benzines, elektromos és diesel opciókkal, és id-kkel tér e vissza
* test_if_getAllValtotipusDao_gets_All_Valtotipus(): Ellenőrzi, hogy a getAllValtotipusDao() metódust meghívva a kézi és automata opciókkal, és id-kkel tér e vissza
* test_if_insertCarDao_inserts_testcar(): Ellenőrzi, hogy egy test-001 rendszámmal, és egyéb paraméterekkel ellátott autót az insertCarDAO($rendszam, $alvazszam, $hajtaslanc_id, $valtotipus_id, $evjarat, $teljesitmeny, $biztositasi_dij, $kilometer, $forgalmi, $autotipus_id) beilleszt e az adatbázisba, azaz az insertCarDAO vissztérési értéke true e.
* test_if_updateCarDao_updates_testcar(): Egy, a rendszámra történő lekérdezéssel megkeresi, majd ellenőrzi, hogy a test_if_insertCarDao_inserts_testcar() teszt során beiktatott kocsi mezőit módosítva, és a Kivezetve dátumot nullon hagyva az updateCarDAO($rendszam, $alvazszam, $autotipus_id, $hajtaslanc_id, $valtotipus_id, $evjarat, $teljesitmeny, $biztositas, $kilometer, $forgalmi, $kivezetve, $carID) true-val tér e vissza, majd a kivezetve értékét valódi dátumra állítva is true-val tér e vissza
* test_if_deleteCarDao_deletes_testcar(): Egy, a rendszámra történő lekérdezéssel megkeresi, majd ellenőrzi, hogy a test_if_updateCarDao_updates_testcar() teszt során módosított 
autó carID-jével meghívva a deleteCarDAO($carID) metódus true-val tér vissza