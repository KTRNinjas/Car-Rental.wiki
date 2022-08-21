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




    A Role-ok létrejötte

 Regisztrációkor minden egyes user megkapja automatikusan az 1-es id-jű role-t, ami a Vásárló Role-nak feleltethető meg

    A Role-ok megváltoztatása

 Az Admin honlapon lehetséges egy felhasználó Role-ját megváltoztatni.
Az Admin honlap

    Adatvédelmi okokból az adminisztrátor nem láthatja az összes regisztrált usert, így úgy oldottuk meg a felhasználók listázását, hogy a Contactokat kereshetővé tettük
    A keresés a Contactok vezeték, keresztnevébek és email címének segítségével történhet. ha ebből a 3 paraméterből valamelyik nem pontos, akkor nem eredményez találatot. A négy input mező egy formban található, amit a name="searchUserRole" nevű gombbal lehet submitolni. Ha nem szerepel a Contact az adatbázisban az adminisztrátor hibaüzenetet kap
    Ha a keresés találatot eredményez, akkor megjelenik a kiválasztott felhasználó vezeték, keresztneve, email címe, és egy legördülő listában kiválasztva jelenlegi Role-ja, valamint egy módosítás gomb name="RoleSubmit" paraméterrel, amit az AdminController searchForUserRole() metódusa hoz létre. Ha ilyen vezeték és keresztnevű és email című felhasználó szerepel az adatbázisban, akkor kiprintelődik a vezeték, keresztnév, email, és egy role-okat tartalmazó legördülő lista a user mostani role-jával kiválasztva
    Az új role kiválasztásával és a módosítás gomb megnyomásával a kiválasztott felhasználó Role-ja update-elődött



 Elfogadási tesztek

    test_Admin_with_nonexistent_user(): ellenőrzi, hogyha olyan vezeték és keresztnevet és email címet keresünk, ami nincs az adatbázisban, akkor nyomtatódjék ki a Nincs ilyen ember az adatbázisban üzenet
    test_Admin_with_existing_user():ellenőrzi, hogy az adatbázisban szereplő userrel kinyomtatódik a user vezeték, keresztneve, email címe, létrejön a legördülő menü az összes létező role-al, és az összes role közül az van kiválasztva, ami a user jelenlegi roleja. Ezután megváltoztatja és el is menti a kiválasztott user role-ját, mindig ráfrissít a lapra, és ellenőrzi, hogy az új role van e kiválasztva a usernek. Végül visszaállítja a user role-ját az eredetire.

Az AdminController

    Az AdminController searchForUserRole() metódusa figyeli, hogy az Admin honlapon megnyomták e a keresés gombot.

    Ha megnyomták, küld egy kérést a RoleService getRoleIDAndRoleNameOfAUserService($email, $vezeteknev, $keresztnev) metódusának, ahová a kért paramétereket a $_POST globális változóból szedi ki.
    Ha a getRoleIDAndRoleNameOfAUserService($email, $vezeteknev, $keresztnev) metódus üres tömbbel tér vissza, akkor kiprinteli a Nincs ilyen ember az adatbázisban üzenetet
    Ha a getRoleIDAndRoleNameOfAUserService($email, $vezeteknev, $keresztnev) metódus NEM üres tömbbel tér vissza, akkor kinyomtat egy formba ágyazott table-t, rak bele egy rejtett mezőt a user-id-jével beégetve a user vezeték, keresztneve és email címe, aztán meghívja az AdminController createRoleLegördülő($roleID, $isTest = false, $testData = []) nevű metódusát.

    A createRoleLegördülő($roleID, $isTest = false, $testData = []) metódus felelős a Role-okat tartalmazó legördülő lista kiprinteléséért. Nem tesztüzemben fogadja az adott felhasználóhoz tartozó jelenlegi Role id-jét.

    Meghívja a RoleService getAllRolesService() metódusát, ami az összes db-ben szerepló role-lal tér vissza.
    Kinyomtatja a getAllRoleService() eredményeit. Az Adminisztrátor számára látható placeholder a role_name lesz, a value pedig a role-id
    Ha a printelendő role-id éppen az, amivel a függvényt meghívták, akkor egy selected attribútumot is printel a tagbe

    Az updateRoleController figyeli, hogy megnyomták e a name="RoleSubmit" nevű gombot

    ha megnyomták akkor kiszedi a $_POST-ból a user id-t és a role-id-t, és meghívja a RoleService updateRoleService($user_id, $role_id); nevű metódusát.
    Végül a header(Location/Admin true,303) metódussal redirectel az admin honlapra, ily módon az elfelejti a POST paramétereket.



 Unit tesztek

    test_if_vasarlo_Is_Preselected_in_legördülő(): ellenőrzi, hogy a createRoleLegördülő($role_id,$isTest,$testData[]) metódus tesztadatokkal és a Service felé való összeköttetéssel elvágva a Vásárló option-re rakja a selected tag-et, ha a vásárló role_id-jét adjuk be a metódusba.
    test_if_admin_Is_Preselected_in_legördülő(): ellenőrzi, hogy a createRoleLegördülő($role_id,$isTest,$testData[]) metódus tesztadatokkal és a Service felé való összeköttetéssel elvágva az Admin option-re rakja a selected tag-et, ha az admin role_id-jét adjuk be a metódusba.
    test_if_fonok_Is_Preselected_in_legördülő(): ellenőrzi, hogy a createRoleLegördülő($role_id,$isTest,$testData[]) metódus tesztadatokkal és a Service felé való összeköttetéssel elvágva a Főnök option-re rakja a selected tag-et, ha a főnök role_id-jét adjuk be a metódusba.

A RoleService

    A getAllRolesService() metódus visszatér a role_dao ban szerepló getAllRoles() metódus eredményeivel
    getRoleIDAndRoleNameOfAUserService($email, $vezeteknev, $keresztnev) visszatér a role_dao ban szerepló getRoleIDAndRoleNameOfAUser($email, $vezeteknev, $keresztnev) eredményeivel
    Az updateRoleService($user_id, $role_id) visszatér a role_dao ban szerepló updateRoleDAO($user_id, $role_id) eredményeivel

A RoleDAO

    A getAllRoles() metódus lekérdezi az összes adatbázisban szereplő Role-t, az eredményeken végigiterál, és visszatér az eredménytömbbel
    A getRoleIDAndRoleNameOfAUser($email, $vezeteknev, $keresztnev) csinál egy lekérdezést a Contact tábla felé, hogy a bemenő paraméterekkel van e record benne, visszatér a táblában szereplő id-vel email címmel, vezetéknévvel és keresztnévvel, a Contacthoz tartozó role_id-vel, és a role_id alapján egy beágyazott lekérdezéssel megadja a role_name-et is.

    Ha a lekérdezés false eredményt ad vissza a függvény üres eredménytömböt küld vissza
    Ha a lekérdezés resulttal tér vissza, akkor a resultot belefejti egy asszociatív eredménytömbbe, melynek kulcsai az id, vezeték, keresztnév,email, role_id és role_name

    Az updateRoleDAO($user_id, $role_id) a user id alapján update-eli a Contact tábla role_id idegen kulcsát a $role_id bemenő paraméterre.



 Adatbázis integrációs tesztek

    test_if_USER_NOT_FOUND_BY_HIS_NAME_AND_EMAIL(): Ellenőrzi, hogy egy adatbázisban nem szereplő userrel meghívva a getRoleIDAndRoleNameOfAUser($email, $vezeteknev, $keresztnev) metódus üres tömbbel tér vissza
    test_if_USER_FOUND_BY_HIS_NAME_AND_EMAIL(): Ellenőrzi, hogy egy az adatbázisban szereplő userrel meghívva a getRoleIDAndRoleNameOfAUser($email, $vezeteknev, $keresztnev) metódus egy asszociatív tömbbel tér vissza, melynek értékei az adott userhez tartoznak
    test_if_all_roles_found_to_fill_legördülő(): Ellenőrzi, hogy a getAllRoles() metódus az összes az adatbázisban szereplő Role-lal tér e vissza
    test_if_Role_updated_to_fonok(): ellenőrzi, hogy az updateRoleDAO(1, 5); paraméterrel sikeresen updatelte e az 1. id-jű Contact role_id-jét 5-ösre
