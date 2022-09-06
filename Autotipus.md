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
* A Autotipus tábla az adatbázisban a fajta táblával egy a többhöz kapcsolatban áll, azaz egy autotipushoz egy fajta tartozhat, de több autotipushoz tartozhat egy fajta. Az idegen kulcs a autotipus táblán található Fajta_ID.
* A Autotipus tábla az adatbázisban a kategoria táblával egy a többhöz kapcsolatban áll, azaz egy autotipushoz egy kategoria tartozhat, de több autotipushoz tartozhat egy kategoria. Az idegen kulcs a autotipus táblán található Kategoria_ID.
* A Autotipus tábla az adatbázisban a környezetvédelmibesorolás táblával egy a többhöz kapcsolatban áll, azaz egy autotipushoz egy környezetvédelmibesorolás tartozhat, de több autotipushoz tartozhat egy környezetvédelmibesorolás. Az idegen kulcs a autotipus táblán található Környezetvédelmi_ID.

