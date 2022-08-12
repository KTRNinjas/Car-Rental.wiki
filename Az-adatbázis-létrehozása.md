# A Filldb.php
* A Filldb.php felelős azért, hogy minden projektrésztvevőnél és az ügyfélnél ugyanazt az adatbázist hozza létre
* Az itt található metódusok gyűjtik össze a különböző funkciókhoz kapcsolódó CRUD műveleteket
## Metódusok
### Az InitDb($kapcsolat) 
metódus a Filldb belépési pontja
1. Dropolja az autokolcsonzo adatbázist
2. Újra létrehozza az autokolcsonzo adatbázist
3. Megfuttatja a TablaFelvetele($kapcsolat), Adatfelvetel($kapcsolat),Tablamegvaltoztatas($kapcsolat) metódusokat
### A TablaFelvetele($kapcsolat) 
futtatja meg a funkciókhoz beinclude-olt táblakészítő metódusokat
### Az Adatfelvetel($kapcsolat) 
futtatja meg a funkciókhoz beinclude-olt insert metódusokat
### Tablamegvaltoztatas($kapcsolat) 
futtatja meg a funkciókhoz beinclude-olt ALTER TABLE metódusokat
### A Query($kapcsolat,$üzenet,$sql) 
metódust használjuk a query műveletek végreahjtására. a $sql bemenőparaméterrel a mysqli_query megcsinálja a műveletet, ha true-bal tér vissza, akkor a Query metódus hozzákonkatenálja a $üzenet szövegéhez a sikeres volt! stringet, és megváltoztatja a betű színét zöldre ha false-al a sikertelen volt! stringet és megváltoztatja a betű színét pirosra
![kép](https://user-images.githubusercontent.com/109238551/184337591-226c4335-8f8e-48bd-b415-ee1964cd4e87.png)

<br><br>&emsp;**_Elfogadási tesztek_**
* test_if_Role_Tábla_És_Roleok_létrehozása_ÉS_Role_Tábla_Megváltoztatása_sikeres_volt_message_displayed(AcceptanceTester $I): Ellenőrzi, hogy a Filldb.php sikeres üzenetet printel e a ROLE táblával kapcsolatos műveletekre 

# A Role táblával kapcsolatos műveletek
A role_data.php file felelős a ROLE táblával kapcsolatos CRUD műveletekért
## Metódusok
### A createRoleTable($kapcsolat) 
hozza létre a Role táblát id-vel és role_name-mel
### Az insertRoles($kapcsolat) 
beilleszti a vásárló, főnök, admin, sales, és autófelvevő role-okat a role table-be
### alterRoleTable($kapcsolat) 
teszi az update-et és a delete-et restricteddé, ha van még olyan contact record, ami a törlendő, vagy updatelendő role-hoz tartozik
<br><br>&emsp;**_Adatbázis integrációs tesztek_**
* test_if_Role_Data_Table_Created(): Ellenőrzi, hogy a createRoleTable($kapcsolat) "A Role tábla létrehozása Sikeres volt!" üzenettel tér vissza
* test_if_Roles_Inserted(): Ellenőrzi, hogy az insertRoles($kapcsolat) metódus a ... role létrehozása sikeres volt! üzenetekkel tér e vissza
* test_if_Role_Table_Altered():Ellenőri, hogy az alterRoleTable($kapcsolat) metódus "A Role tábla megváltoztatása Sikeres volt!" üzenettel tér e vissza
* test_if_Role_Cant_Be_Deleted_if_user_belongs_to_it(): 
1. létrehoz az adatbázisban egy testusert és egy a userhez tartozó testrole-t. 
2. Ellenőrzi, hogyha megróbáljuk törölni a role-t a user törlése nélkül, akkor a role törlése sikertelen
3. Törli a testusert
4. Ellenőrzi, hogyha megróbáljuk törölni a role-t a user törlése nélkül, akkor a role törlése sikeres
 


