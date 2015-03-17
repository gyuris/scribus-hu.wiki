Ez az oldal a Scribus 1.5 fejlesztői verzió fordítási naplója.




# Alapelvek #

A fordítás legalapvetőbb elvei, melyet követünk: http://wiki.hup.hu/index.php/Ford%C3%ADt%C3%A1s_HOGYAN

Saját fordítási alapszótár: http://wiki.scribus.net/index.php/Glossary_of_technical_terms_used_in_Scribus_and_its_translations

Mivel a program szakmai, ezért szakmai nyelvezetet kell alkalmazni. Olyan esetekben, ahol nincs magyar megfelelő a szakmai elterjedtség számít. Ezért referencia az Adobe InDesign szóhasználata. Ennek súgója: http://help.adobe.com/en_US/InDesign/6.0/ és http://help.adobe.com/hu_HU/InDesign/6.0/

A szóhasználat törekedjen azonosságra a többi szabad szoftverrel, leginkább az Inkscape és az OpenOffice Writer áll közel. Ennek szótára: http://en.hu.open-tran.eu/

Szóalkotást, eltérő terminológiát kerülni kell. Csak indokolt esetben alkossunk új szót (lásd a glif szót).

# 2012-01-08 #
A kiindulási alap [Scribus 17184](http://scribus.net/websvn/revision.php?repname=Scribus&path=%2Ftrunk%2FScribus%2F&rev=17184&peg=17184) commitja volt {állapot: 13946}. A Scribus 1.4 fordítását elmentettem QT Nyelvész kifejezéstárba, majd ráengedtem az automatikus fordítást {állapot: 18334}. Ezután nekiláttam  felületeknek: Beállítások, Dokumentum beállításai, Tulajdonságok paletta, Stílusok... és még sok más {állapot: 20089 lefordított szó magyarul}.

Néhány szakkifejezés:
  * mesh = színátmenetes háló
  * weld (hegeszt) = egymáshoz rögzített elemek

A jelenlegi állapot [beküldve](http://bugs.scribus.net/view.php?id=10501) és feltöltve ide a tárolóba (rev69).