# Az Autotipus Tábla szerkezete
##  Az Autotipus Tábla mezői
* ID
* Márka: VARCHAR mező, ahol a kocsi márkája szerepel
* Tipus: Varchar mező, ahol a kocsi tipusa szerepel
* Fajta_ID: unsigned int mező,  fajta táblában található Fajta_neve id-ja
* Kategoria_ID: unsigned int mező, a kategoria táblában található Kategoria id-ja
* Prémium: BOOLEAN mező
* Környezetvédelmi_ID: unsigned int mező, a környezetvédelmibesorolás táblában található KörnyezetvédelmiBesorolás id-ja

### Kapcsolatok
* Az autotipus tábla az adatbázisban a fajta táblával egy a többhöz kapcsolatban áll, azaz egy autó típushoz egy fajta tartozhat, de több autótpushoz tartozhat egy fajta. Az idegen kulcs a autótípus táblán található Fajta_ID.
* Az autotipus tábla az adatbázisban a kategoria táblával egy a többhöz kapcsolatban áll, azaz egy autó típushoz egy kategoria tartozhat, de több autótípushoz tartozhat egy kategoria. Az idegen kulcs a autótípus táblán található Kategoria_ID.
* Az autotipus tábla az adatbázisban a környezetvédelmibesorolás táblával egy a többhöz kapcsolatban áll, azaz egy autó típushoz egy környezetvédelmibesorolás tartozhat, de több autótípushoz tartozhat egy környezetvédelmibesorolás. Az idegen kulcs a autótípus táblán található Környezetvédelmi_ID.

## Autotipus funkciók
### Új autó típus felvétele/módosítása/törlése
Az AutoTipusFelvetel honlapon lehetséges új autotupus felvenni, módosítani, vagy törölni
### Az Autotipusfelvetel honlap
Ezt nem tudom most megcsinalni kell a PHP admin
<br><br>&emsp;**_Elfogadási tesztek_**
* public function test_if_Role_Tábla_És_Roleok_létrehozása_sikeres_volt_message_displayed():
1. Ellenőrzi, hogy a Filldb-ben felvett autó típus összes adata látható e a honlapon




