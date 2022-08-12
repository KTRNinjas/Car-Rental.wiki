# Roles

***

A regisztrált felhasználókat az autókölcsönzőben betöltött szerepköreik alapján különböző role-okba osztjuk be.<br><br>
## Szerepkörök
* _Vásárló_: Az alaprole, amivel az autókölcsönzőtől lehet kocsit bérelni. Regisztrációjakor minden user ezt a role-t kapja meg<br>
* _Autófelvevő_: Az autótípusok felvételére és az egyedi autók felvételére feljogosító role<br>
* _Sales_: A vevők kiszolgálására feljogosító Role, amin kocsikat lehet kiadni<br>
* _Admin_: A rendszerben levő userek Role-jainak megváltoztatására feljogosító Role<br>
* _Főnök_: Az autótípusonkénti árfelvételre feljogosító role<br>
## Adatbázis szerkezet
### A Tábla mezői
* id
* role_name: Varchar mező, ahol az adott role neve szerepel
### Kapcsolatok
* A Role tábla az adatbázisban a Contact táblával áll egy a többhöz kapcsolatban, azaz egy Role-hoz több user tartozhat, egy user viszont csak egy role-hoz tartozhat. 
* Az idegen kulcs a Contact tábla Role_id oszlopában van elraktározva
* Az egyedi Role update és deletelése esetén az adatbázis megköveteli, hogy a role megváltoztatása, vagy törlése csak akkor történhet meg, ha nem tartozik hozzá Contact.
## Role funkciók
* ### A Role-ok létrejötte<br>
Regisztrációkor minden egyes user megkapja automatikusan  az 1-es id-jű role-t, ami a Vásárló Role-nak feleltethető meg
* ### A Role-ok megváltoztatása
