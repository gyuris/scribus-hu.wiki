Ez az oldal a Scribus 1.4 stabil verzió fordítási naplója.



# Alapelvek #

A fordítás legalapvetőbb elvei, melyet követünk: http://wiki.hup.hu/index.php/Ford%C3%ADt%C3%A1s_HOGYAN

Saját fordítási alapszótár: http://wiki.scribus.net/index.php/Glossary_of_technical_terms_used_in_Scribus_and_its_translations

Mivel a program szakmai, ezért szakmai nyelvezetet kell alkalmazni. Olyan esetekben, ahol nincs magyar megfelelő a szakmai elterjedtség számít. Ezért referencia az Adobe InDesign szóhasználata. Ennek súgója: http://help.adobe.com/en_US/InDesign/6.0/ és http://help.adobe.com/hu_HU/InDesign/6.0/

A szóhasználat törekedjen azonosságra a többi szabad szoftverrel, leginkább az Inkscape és az OpenOffice Writer áll közel. Ennek szótára: http://en.hu.open-tran.eu/

Szóalkotást, eltérő terminológiát kerülni kell. Csak indokolt esetben alkossunk új szót (lásd a glif szót).

# 2010-03-09 #

## Fordított részek, célok ##

  * New Document / Új dokumentum paletta
    * CommonStrings
    * MarginWidget
    * MasterPagesPalette
    * PresetLayout
    * NewDoc
    * NewFromTemplatePlugin
  * Menük:
    * ScribusMainWindow
  * Paletták, ablakok
  * Ablakok: Properties
    * PropertiesPalette

## Helyesírási javítások ##

  * Mester oldal >> mesteroldal;
  * Szöveg keret >> szövegkeret;
  * Kép keret >> képkeret;
  * Réteg jelző >> rétegjelző;
  * Oldal rács >> oldalrács;
  * JavaSzkript >> JavaScript (nem íródik át);
  * párbeszéd ablak >> párbeszédablak

## Terminológia ##
  * Show: mutat >> megjelenít (pongyola)
  * Script: szkript >> parancsfájl (pongyola),
  * Próbamondat: Egy hűtlen vejét fülöncsípő, dühös mexikói úr Wesselényinél mázol Quitóban
  * A táblázatnak oszlopai vannak, a szövegkeretnek hasábjai.
  * Orientation >> tájolás
  * Inicializál >> előkészít
  * Font: betű (egy darab betű értelemben), betűkészlet vagy betűcsalád (amit telepítünk), de nem „betűtípus”. Lásd: http://en.hu.open-tran.eu/.
  * Ligature: magyarul valóban betűpár, de DTP programban szakkifejezésként ligatúra
  * Save as: ment másként >> mentés másként

## Kifejezések ##
  * 3-fold, tri-fold, trifold: Háromrét hajtott >>> http://help.adobe.com/hu_HU/InDesign/6.0/WSa285fff53dea4f8617383751001ea8cb3f-704ba.html
  * 4-fold: Négyrét hajtott >>> http://nestpressnyomda.hu/boritek-nyomtatas.html
  * Protanopia: Protanópia; Deuteranopia: Deuteranópia; Tritanopia: Tritanópia >>> http://hu.wikipedia.org/wiki/A_sz%C3%ADnl%C3%A1t%C3%A1s_zavarai
  * Protuding, Protrusion
  * Hanging Punctuation: (Függő központozás) Túllógó írásjelek >>> http://help.adobe.com/hu_HU/InDesign/6.0/WSa285fff53dea4f8617383751001ea8cb3f-6dbca.html http://en.hu.open-tran.eu/suggest/%22Hanging%20Punctuation%22
  * Glyph: Glif – szakkifejezésként, mint a „hieroglif” szóban
  * Master page: Mesteroldal >>> http://help.adobe.com/hu_HU/InDesign/6.0/WSa285fff53dea4f8617383751001ea8cb3f-7101a.html
  * Absolute/Relative Colorimetric: Abszolút/relatív színmérés >>> http://en.hu.open-tran.eu/suggest/Colorimetric
  * Darken: Sötétítés; Lighten: Világosítás; Hue: Színezet (Színárnyalat nem szemcsézésnél); Saturation: Telítettség; Color: Szín; Luminosity: Fényintenzitás; Multiply: ~~Szendvicspozitív~~ (Szorzás [Inkscape](Inkscape.md)); Screen: ~~Szendvicsnegatív~~ (Kivetítés [Inkscape](Inkscape.md)); Dissolve: (Áttűnés [Ooo](Ooo.md)); Overlay: Átfedés; Hard Light: Kemény fény; Soft Light: Lágy fény; Difference: Különbség; Exclusion: Kivétel; Color Dodge: Színfakítás; Color Burn: Színégetés >>>  InDesign CS4 http://help.adobe.com/hu_HU/InDesign/6.0/WSa285fff53dea4f8617383751001ea8cb3f-6eb0a.html http://help.adobe.com/en_US/InDesign/6.0/WSa285fff53dea4f8617383751001ea8cb3f-6eb0a.html
  * First Line Offset: Első alapvonal eltolása >>> InDesign CS4
  * Flat cap, round cap, square cap: tompa vonalvég, négyzetszerű vonalvég, lekerekített vonalvég >>> InDesign, Inkscape
  * Milter join, bevel join, round join: hegyes sarok, levágott sarok, lekerekített sarok >>> Inkscape
  * Move one level down, Move one level up, Move to back, Move to front: Egy szinttel lejjebb helyezés, Egy szinttel feljebb helyezés, Alulra helyezés, Felülre helyezés >>> Inkscape
  * Bounding box: Határoló doboz >>> Inkscape, KDE
  * Contour Line: Kontúrvonal

## Glif vizsgálódás ##
A glyph kérdésében elég nagy szórás alakult ki: szimbólum, betűkép, betűalak, glif. Emiatt gyűjtésbe kezdtem: szimbólum (Microsoft), karakterjel (Adobe InDesign), betűrajzolat (Inkscape). Így még nagyobb lett a szórás. Tehát, ha nincs még egységes terminológia, akkor próbáljunk alkotni. Ertékelem a lehetőségeket előnyökkel és hátrányokkal:
  1. glif (átírásos megközelítés): Könnyen felismerhető az angol párja. A magyar hieroglif szóban már meghonosodott. Az előző ellenére önmagában állva elég fura, nem meghonosodott. A görög eredeti szó, amely francia és angol közvetítéssel érkezett a magyarhoz: γλυφή, ennek átírása: glyphé, vagy kevésbé tudományosan: glüfé lenne (esetleg glifé), de nem glif.
  1. betűkép, betűrajzolat, betűalak (etimológia megközelítés): a γλυφή jelentése: véset, amit kivéstek.  Az etimológiai alapelvnek kb. megfelelnek.
  1. szimbólum: A szimbólum jelentése sokkal tágabb http://en.wikipedia.org/wiki/Glyph, http://hu.wikipedia.org/wiki/Szimb%C3%B3lum Egy görög szót egy másik görög szóra fordítani nem túl nagy fordítói dicsőség.
  1. karakterjel (meghonosodott? Kifejezés): Az Adobe InDesign mindenképpen mértékadó, még akkor is ha nem a legszebb fordítás. Ha azt akarom, hogy a szakma megértse, ezt kellene használni (vagy az átírást). A karakterjel nem fedi a glyph értelmét. A glyph a formára utal, nem arra, hogy jelentéshordozó, tehát a „jel” szó nem lenne ide való, éppúgy ahogy a szimbólum sem. A karakter pedig túl számítástechnikai szó, pedig a glyph kifejezés a számítógép előtti nyomdászatban is megvolt már.
  1. írásjel (több wikipédia szócikkben előfordul, hogy ezzel fordítják): Ez már foglalt terminológia: (.,?!)

A „glif” lett a győztes

# 2010-03-19 #

## Frissítés ##

A fordítandó fájl frissítettem a tárolóból. Márc. 15-én ott volt frissítés. Tehát ezzen a frissen dolgozom.

## Pércsy Kornél javaslatai ##
  1. Új dokumentum menüben a margók beállításánál a bal és a jobb margó beállítás felugró helpjének a szövegének az alábbi része egyforma: „ezzel a távolsággal lehet megadni a kötésbeni margót.” – ezt ki kellene hagyni, mert itt csak zavaró lehet. Viszont ha többoldalas dokumentumot akarok beállítani akkor is ez a szöveg jön elő, holott a belső a kötésbeni margó, a külső az nem kötésbeni margó. >> Sajna nem megy, ezt nincs lehetőségem változtatni. Csak le tudom fordítani.
  1. Dokumentum beállításoknál – Eszközök között szövegszín, textstroke, stb. szerintem nem „árnyékolás”-t kellene írni, mert itt a szín árnyalatára (esetleg szín telítettség, vagy színárnyalat) gondolunk. A szövegnek (és az objektumoknak) lehet külön „árnyékuk” is, akár más színnel is. >> OK, „Árnyalás” lett belőle
  1. Ugyanitt, képek skálázásánál a "link" ikon helpje: Vízszintes és függőleges skálázás mértéek azonos maradjon: mértéke >> OK
  1. Vagy egyszerűsítve csak „arányok méretezés”. >> OK, ez lett: „Vízszintes és függőleges méretezés aránya azonos maradjon”
  1. Viszont a „skálázást” is ki lehetne cserélni (mindenhol) „méretezés”-re >> OK
  1. Ugyanitt a kitöltőszín árnyékolás – árnyalat. >> OK, mint az előzőnél.
  1. A „vonal”-nál pl. Árnyékolás: a helpjében pedig csak egyszerűen „színtelítettség”. >> OK, a „Saturation” helyes fordítása csak „Telítettség”.
  1. Elválasztó – a „Legrövidebb szöveg:” helyett lehetne a „Legrövidebb szó:” utána pedig a „Karakterek” helyett csak „betű”. >> OK, „Legrövidebb szó:” + „karakter” lett.
  1. PDF exportálás – Általános – Tömörítési minőség? Ezt el kellene dönteni, hogy a tömörítés minőségére, vagy a mértékére vonatkozik. De ami a fontosabb, ha azt írom, hogy maximális, akkor a végén minimális legyen (vagy maximum, minimum). >> Compression Quality, nem bántottam, jó ez így.
  1. Ugyanitt a „Könyvjelzők belefoglalása” helyett lehetne a „beágyazása”. >> OK
  1. Színkezelés.: – „Renderelési prioritások” – nem tudom ehelyett van-e magyar(abb) kifejezés, de jó lenne… >> Ez szakkifejezés, lásd: http://www.linuxvilag.hu/content/files/cikk/62/cikk_62_68_74.pdf
  1. Alatta a „Képek:” listájában „Abszolút színmérési” jobb lenne. >> OK
  1. Beállítások – Nyomtató – „PDF magyarázatok és linkek belefoglalása” – …beágyazása? >> OK
  1. „Nyomtatás szürkeskálában” helyett „szürkeárnyalatos nyomtatás” jobb lenne. >> OK
  1. Az „Elővizsgáló” is sok helyen előfordul. Nem tudom, hogy lehetne-e „Előzetes vizsgálat”-nak írni? >> Hm … lásd mások javaslatait a témában kissé alább. Egyelőre marad a jelenlegi.
  1. Gyorsbillentyűk: „Csoport” – „Csoportosítás”. >> OK, remélem mást nem rontottam el, mert van ahol „csoport” értelemben kell álljon.
  1. Külső eszközök – „Anti-alias” szöveg, grafika -- „Élsimított” szöveg, grafika. >> OK

## Helyesírási javítások ##
  * Szín kezelés >> színkezelés
  * Jelölő négyzet >> Jelölőnégyzet
  * Oldal méret >> Oldalméret

## Kifejezések ##
  * Transparency: Átlátszóság, ~~nem atlátszhatóság~~ >>> http://en.hu.open-tran.eu/
  * Saturation: Telítettség >>> http://en.hu.open-tran.eu/
  * Rendering Intents: Renderelési prioritások >>> http://www.linuxvilag.hu/content/files/cikk/62/cikk_62_68_74.pdf
  * Grayscale: Szürkeárnyalatos >>> http://en.hu.open-tran.eu/
  * Preflight Verifier: Elővizsgáló (Ellenőrzés levilágítás előtt [lenne a szakszó](Ez.md), Ellenőrző, Előnézet-ellenőrző, Ellenőrzés exportálás előtt, Exportálás ellenőr, Exportálási ellenőrző, Elővizsgáló, Előzetes vizsgálat, Előzetes vizsgáló) >>> http://groups.google.com/group/openscope/t/73f62be265cf309c
  * Inset (border): Bemélyített (keret) >>> http://www.arcania.hu/Informatika/HTML/style/border-style.html
  * Crop Marks, Registration Marks, Bleed Marks, Color Bars, Page Information: Vágójelek, Passzerjelek, Kifutójelek, Színellenőrző csíkok, Oldalinformációk >>> InDesign CS4
  * Simlink: Szimbolikus hivatkozás

## További fordítások ##

Több helyen, többfélét javítottam. Elsősorban úgy, hogy néztem a működő programot és a hiányosságokat fordítottam. Arra törekedtem, hogy több kontextust nézzek át és zárjak le.

# 2010-03-20 #

## Kifejezések ##
  * Color stops: (szín)fázis >>> Inkscape
  * Control Points: Vezérlőpontok és nem ~~kontrollpontok~~
  * Clipping path: Vágógörbe (PSD, TIFF képeket támogat a Scribus) >>> http://help.adobe.com/hu_HU/Photoshop/11.0/WSfd1234e1c4b69f30ea53e41001031ab64-7713a.html Pl. http://designorati.com/articles/t1/graphic-design/731/scribus%E2%80%93an-overview.php/2 és http://www.designfreebies.org/free-images/free-images-144-objects-with-photoshop-clipping-path/
  * Multiple Duplicate: Sokszorosítás >>> OpenOffice
  * Lock, Locked, Unlock, Unlocked: Zárolás, Zárolt, Zárolás feloldása, Feloldott zárolás >>> http://en.hu.open-tran.eu/
  * Scratch Space: Firkahely >>> saját terminológia, utánajártam mit jelent ez
  * Ignore: Mellőz ~~Figyelmen kívül hagy~~

## Fordított részek ##
  * Ablakok: Properties
    * NodePalette (Csomópontok szerkesztése + kiegészítve különleges képekkel [vágógörbék])
    * ExtImageProps
  * Windows: Outline – Szerkezet
    * OutlinePalette
  * Windows: Scrapbook – Gyűjtőalbum
    * Biblio
  * Windows: Layers – Rétegek
    * LayerPalette OK

# 2010-03-23 #

## Lefordítva ##
  * Helyesírás-ellenőrzés (F7)
    * AspellPlugin
    * AspellPluginBase
    * AspellPluginImpl
  * Oldalak rendezése (Windows: Arrange Pages)
    * PagePalette
    * PageLayouts
  * Oldaltulajdonságok kezelése, Oldal beszúrása párbeszédablak
    * arginDialog
  * Távolságok ablak (Windows: Measurements)
  * Műveletelőzmény ablak (Windows: Action History)
    * UndoPalette
  * Elővizsgáló ablak (Windows: Preflight Verifier) és Dokumentumbeállítások ellenőrzés rész
    * CheckDocument
    * TabCheckDoc
  * Igazítás és elosztás (Windows: Align and Distribute) ez már kész volt előzőleg.
  * Két plusz kontextus (eredetileg az oldalméretek nevei miatt):
    * QObject
    * QMessageBox
  * Néhány véletlenül talált elgépelés, félrefordítás.

## Helyesírás ##
  * Helyesírás ellenőrzés >> helyesírás-ellenőrzés >>> OpenOffice
  * Helyesírás ellenőrző >> helyesírás-ellenőrző >>> pl. http://magyarispell.sourceforge.net/
  * Művelet előzmény >> Műveletelőzmény
  * Betű korvonal szín >> Betűkörvonal-szín
  * Betűszín árnyék >> Betűszín-árnyék
  * Betűkörvonal árnyék >> Betűkörvonal-árnyék
  * Bekezdés stílus >> Bekezdésstílus
  * Karakter stílus >> Karakterstílus
  * Vonal stílus >> Vonalstílus
  * Karakter sorozat >>  Karaktersorozat
  * Indító képernyő >> Indítóképernyő
  * Levelező lista >> Levelezőlista

## Kifejezések ##
  * Selection: ~~Kiválasztás~~ Kijelölés
  * Word tracking: Szavak közötti térköz, röviden „szóköz”
  * Placed PDF: elhelyezett PDF >>> http://help.adobe.com/hu_HU/InDesign/6.0/WSa285fff53dea4f8617383751001ea8cb3f-6bd7a.html
  * Sablontípusok: Newsletters: Hírlevelek, Brochures: Brosúrák, Catalogs: Katalógusok, Flyers: Szórólapok, Signs: Feliratok, Cards: Levelezőlapok, Letterheads: Levélfejlécek, Envelopes: Borítékok, Business Cards: Névjegykártyák, Calendars: Naptárak, Advertisements: Hirdetések, Labels: Címkék; Menus: Étlapok, Program: Programok, PDF Forms: PDF űrlapok, PDF Presentations: PDF bemutatók, Magazines: Magazinok, Posters: Plakátok, Announcements: Hirdetmények, Text Documents: Szöveges dokumentumok, Folds: Hajtogatott ívek; Media Cases: Média tokok; Own Templates: Saját sablonok
  * Attribute >> Jellemző
  * Propertie >> Tualjdonság
  * Papírformátumok: >>> InDesign alapján fordítás nélkül, szakkifejezés! >>> Papírméretek felsorolása http://www.convertworld.com/hu/papirmeret/
    * Foolscap: „Folio” magyar területen
    * Comm10E: US Common #10 Envelope http://qt.nokia.com/doc/qtopia1.7/html/qprinter.html
    * DLE
    * Quarto >>> http://hu.wikipedia.org/wiki/F%C3%B3li%C3%B3
  * Basepoint: Alappont >> Pércsy Kornél
  * Out of bounds: Megengedett értéken kívül van

## Stílus ##
  * Tényleg törölni akarja? >> Valóban törölhető? (egységesítés)
  * Change: ~~Változtatása~~ >>> Módosítása
  * Shape: Alak >>> Alakzat (önállóan alakzat; de, a keretnek már alakja van és nem alakzata)

## Hibajavítások ##
  * http://code.google.com/p/scribus-hu/issues/detail?id=1
  * http://code.google.com/p/scribus-hu/issues/detail?id=2
  * http://code.google.com/p/scribus-hu/issues/detail?id=3
  * http://code.google.com/p/scribus-hu/issues/detail?id=4

# 2010-03-29 #
## Kifejezések ##
  * PDF Annotation: PDF megjegyzés; PDF link annotation: PDF hivatkozás megjegyzés; PDF text annotation: PDF szöveg megjegyzés;	PDF field: PDF mező; PDF Bookmark: PDF könyvjelző >> OpenOffice + http://www.linuxvilag.hu/content/files/cikk/62/cikk_62_68_74.pdf + http://help.adobe.com/hu_HU/Reader/9.0/index.html
  * PDF Articles: PDF cikkek
  * Link: Hivatkozás >> Opentran
  * Border: Szegély >> OpenOffice, Word 2007
  * Kép effektusok között: Brightness: fényerő; Posterize: Poszter; Blur: elmosás >> Gimp
  * Monotone, duotone, tritone: Egyszínű, kétszínű, háromszínű >> Illustrator, http://help.adobe.com/hu_HU/Illustrator/14.0/WS714a382cdf7d304e7e07d0100196cbc5f-656aa.html
  * Help: menüben „Súgó” és nem ~~segítség~~
  * Párbeszédablakok gombjai: OK: Rendben OK; Cancel: Mégsem; Apply: Alkalmazás; Defaults: Alapállapot >> OpenOffice
  * Line spacing: Sorköz >> http://wiki.scribus.net/index.php/Glossary_of_technical_terms_used_in_Scribus_and_its_translations
  * Bezier curve: Bézier görbe és nem ~~Bezier~~ >> Magyar Ispell Szótár
  * Margin Guides: Margósegédvonalak >> InDesign http://help.adobe.com/hu_HU/InDesign/6.0/WS045460C6-5455-44d9-AB0A-3171FBD01A0F.html

## Lelovics Zoltán cikkei ##

Több, apróbb változás. Az említésre méltóak:

  * http://www.linuxvilag.hu/content/files/cikk/59/cikk_59_59_65.pdf
    * Snapping/Snap: ~~Tapadás~~ >>> Illesztés >> OpenOffice, Inkscape
    * Print Separations: ~~Elválasztó oldal nyomtatása~~ >>> Nyomtatás színrebontással
  * http://www.linuxvilag.hu/content/files/cikk/60/cikk_60_63_67.pdf
    * Text Stroke: Szövegkörvonal
    * Stroke color: Körvonal színe (a keret körvonala)
    * Hyphen – kötőjel, Underscore – aláhúzásjel
    * Aspect Ratio: Méretarány ~~Oldalarány~~
    * Arrows, Start Arrow, End Arrow: Vonalvégződések; Vonalvégződés, Vonalkezdet
    * Stepping: Lépésköz (kicsinyítés és nagyítás)
  * http://www.linuxvilag.hu/content/files/cikk/62/cikk_62_68_74.pdf
    * Beállítások > Színkezelés fordítása (több)
    * Black Point Compensation: Fekete pont kiegyenlítés >> http://www.linuxvilag.hu/content/files/cikk/36/cikk_36_18_23.pdf
    * PDF Export fordítások (több)
    * Binding: ~~Fedél~~ Kötés
  * http://www.linuxvilag.hu/content/files/cikk/66/cikk_66_72_76.pdf
    * PDF megjegyzések fordításának javítása

## Befejezett kontextusok ##
  * PDF megjegyzések tulajdonságai
    * Annota
  * Beállítások/Dokumentum beállításai > Kijelző
    * TabDisplay
  * Kép effektusok
    * EffectsDialog
    * CurveWidget
    * ImageInfoDilog
  * Súgó
    * HelpBrowser
  * Exportálás képként
    * ExportBitmap
    * ExportForm
  * Beállítások > Általános
    * TabGeneral
  * Beállítások > Dokumentum
    * TabDocument
  * Beállítások > Segédvonalak
    * TabGuides
  * Beállítások > Tipográfia
    * TabTypography
  * Beállítások > Betűkészlet
    * FontListModel

# 2010-04-04 #

Húsvétvasárnapi állapot: A teljes Fájl menü és minden almenüje le van fordítva. Ebből ugyebár a nagy falat a Beállítások ablak volt. Alább jelezve a fontosabb változások.
A jelzetteken kívül még egy elgépelési hibaellenőrzést is futtattam rajta a huspell-po segítségével, így 138 elgépelési hibát is sikerült javítani.

## Javítások ##
  * Reset: Alapállapot, Alapállapotba hozás
  * Faild: sikertelen; failed with exitcode: Sikertelen, %1 kóddal lépett ki  >>> Opentran

## Kifejezések ##
  * Under Color Removal: Színvisszavétel (Sötét szín eltávolítás) >>> http://brtkr.extra.hu/iroda/dtpdic.html és http://artlabor.hu/index.php?id=32
  * Separation (plate): Színbontási lap http://help.adobe.com/hu_HU/InDesign/6.0/WSa285fff53dea4f8617383751001ea8cb3f-702ea.html
  * Ink coverage: Felületkitöltés http://help.adobe.com/en_US/InDesign/6.0/WSa285fff53dea4f8617383751001ea8cb3f-702ea.html
  * További hatások (PDF 1.5 esetén:) Push: görgetés; Cover: beúsztatás; Uncover: kiúsztatás; Fade: Áttünés
  * Tabulátorok igazítása: Balra, Jobbra, Középre, Tizedesjelhez, Tizedesponthoz >>> OpenOffice

## Befejezett kontextusok: ##
  * Beállítások > Eszközök
    * TabTools
  * Beállítások > Betűkészletek
    * FontPrefs
    * FontComboH
  * Beállítások > Nyomtató; Fájl > Nyomtatás; Fájl > Nyomtatási előnézet
    * TabPrinter,
    * PrintDialogBase,
    * Ppreview
  * Beállítások > Színkezelés
    * CMSPrefsBase
  * Beállítások > PDF Exportálás
    * TabPDFOptions
  * Beállítások > Dokumentum elem jellemzők
    * DocumentumItemAttributes
    * PageItemAttributes
  * Beállítások > Tartalomjegyzék és jegyzékek
    * TOCIndexPrefs
  * Beállítások > Gyorsbillentyűk
    * TabKeybordSortcutsWidget
  * Beállítások > Gyűjtőalbum
    * TabScrapbook
  * Beállítások > Külső eszközök
    * TabExternalToolsWidget
  * Beállítások > Vegyes
    * TabMiscellanues
  * Dokumentum beállítások > Szakaszok
    * DocSections
  * Dokumentum beállítások > Dokumentum információk
    * DocInfos
  * Tulajdonságok > Szöveg > Hasábok és távolságok > Tabulátorok kezelése
    * TabRuler
  * Mentés sablonként
    * CustomFDialog
  * Mentés SVG-ként
    * SVGExportPlugin

# 2010-04-20 #

A fő munka a Szerkesztés és az Elem menüpontokból elérhető felületek fordítása volt.

## Elkészült kontextusok ##
  * PDF Export és Nyomtatás > oldaltartomány készítés párbeszédablak
    * CreateRangepl
  * Szerkesztés >> Forrás szerkesztése
    * LatexEditor
    * Itt egy halom szöveg nem lefordítható: Latex, Gnuplot, Pov-Ray
  * Szerkesztés > Színek
    * CMYKChoose
  * Szerkesztés > Színek cseréje javítás
  * Szerkesztés > Stílusok
    * StyleManager
    * SMCStyleWidget
    * SMCharacterStyle
    * SMColorCombo
    * SMFontComboH
    * SMLineStyle
    * SMLineStyleWidget
    * SMPLineWidget
    * SMStyleImport
    * StyleSelect
  * Szövegszerkesztő
    * FontPreview
    * SearchReplace
  * Elem >  Sokszorosítás
    * MultipleDuplicate
  * Elem > Átalakítás
    * TransformDialog
    * TransformDialogBase
    * TranformEffectPlugin
  * Elem > Útvonal eszközök > Lencse effektus
    * LensDialogBase
    * LensEffectsPlugin
  * Elem > Útvonal eszközök > Útvonal a körvonalból
    * PathStrokerPlugin
  * Elem > Útvonal eszközök > Mintha az útvonal mentén
    * PathAlongPathPlugin
    * PathDialogBase
  * Elem > Útvonal eszközök > Útvonalak összekapcsolása
    * PathConnectPlugin
    * PathConnectDialogBase
  * Elem > Útvonal eszközök > Sokszög elvágása
    * PathCutPlugin
  * Elem > Útvonal eszközök > Útvonal műveletek
    * PathFinderBase
    * PathFinderDialog
    * PathFinderPlugin
  * Elem > Útvonal eszközök > Útvonal darabolása
    * SubdividePlugin

## Kifejezések ##
  * Redo: Újra~~végrehajtás~~
  * Block: Sorkizárt ~~Klisé~~

## Javított hibák ##
  * http://code.google.com/p/scribus-hu/issues/detail?id=5
  * http://code.google.com/p/scribus-hu/issues/detail?id=6

# 2010-04-21 #

Fő tevékenység a Beszúrás, Oldal, Nézet főmenüpontokból elérhető felületek fordítása volt.

## Befejezett kontextusok ##
  * Beszúrás > Keret
    * InsertAFrame
  * Beszúrás > Kép
    * PageItem\_ImageFrame
  * Beszúrás > Renderelő keret
    * PageItem\_LatexFrame
  * Beszúrás > Glif
    * CharSelect
    * CharSelectEnhanced, kifejezések forrása: http://l10n.gnome.org/POT/gucharmap.gnome-2-16/gucharmap.gnome-2-16.hu.po
    * UnincodeSearch
  * Beszúrás > Helykitöltő szöveg
    * LoremManager
  * Beszúrás > Vonalkód
    * Barcode
    * BarcodeGenerator
    * BarcodeGeneratorBase
  * Oldal > Segédvonalak kezelése
    * GuideManager
  * Szerkesztés > Minden kijelölése haladó módon
    * SelectDialog
    * http://code.google.com/p/scribus-hu/issues/detail?id=7
  * Szövegkereten > Szöveg betöltése >
    * tfDia
    * tfFilter
  * Egyéb:
    * LoadSavePlugin

# 2010-04-22 #

## Hibajavítások ##
  * Angol, nem fordított szavak törlése a fordításból: RGB, CMYK, HSV, DPI, PPI, „ %”, „ °”, „ pt”, PDF, JPG, TIFF, PSD, EPS, PS, JPG2000

## Befejezett kontextusok ##
  * Szerkesztés > Színek kezelése
    * ColorManager
  * Extrák > Színkerék
    * ColorWheel, szakkifejezések: http://www.webragacs.hu/2010/02/a-szinelmelet-3-resz-keszits-sajat-palettat/
    * ColorWheelPlugin
  * Fájl > Kilövés (nincs benne az 1.3.6-ban ilyen menüpont…)
    * Imposition
    * ImpositionBase
    * ImpositionPlugin
  * Extrák > Képek kezelése
    * PicSearchOptions
    * PicStatus
  * Indítás parancsértelmezőben (pl. scribus -h)
    * ScribusQApp
  * Súgó > Frissítések ellenőrzése
    * UpgradeChecker
  * Egyéb
    * ScribusDoc

Elkészült az első teljes fordítás! Az első "unnamed" kontextust nem fordítjuk le, mert a programozási felületet nem fordítjuk. Lehet, hogy jobb lenne a python hibaüzenetek fordítását is törölni.

# 2010-05-27 #
## Fordítási javítások ##
  * Print sepatarion: Nyomtatás színrebontással http://bugs.scribus.net/view.php?id=5921
  * Sticky Tools: Megmaradó eszközök http://lists.scribus.info/pipermail/scribus/2010-March/037685.html
  * Collect for Output: ~~Összegyűjtés kiírásra~~ > Csomagolás >> InDesign
  * Néhány javaslat http://bugs.scribus.net/view.php?id=6163

## Gyorsbillentyűk a fontosabb felületeken ##
  * Főmenü, Fájl
  * továbbiakhoz várakozunk erre a hibára: http://bugs.scribus.net/view.php?id=9114
## Rövid szavak ##
Első verzió elkészült, a letölthető állomány tartalmazza a diff-et.

# 2010-06-16 #
  * Bejelentett hibák javítása:
    * http://code.google.com/p/scribus-hu/issues/detail?id=9
    * http://code.google.com/p/scribus-hu/issues/detail?id=10
    * http://code.google.com/p/scribus-hu/issues/detail?id=11
    * http://code.google.com/p/scribus-hu/issues/detail?id=12
  * N-Up Printing → Több oldal egy lapra
  * Szín modell → Színmodell
  * Lefordítatlan kifejezés: Betűkészlet előnézet ablak címsora
  * Ablak > Cím → Címsor
  * Igazítás és elosztás: Viszonylagos → Viszonyítás

# 2010-06-21 #
  * Új fordítás: Elkészült a Renderelő keret fordítása, ezt beküldöm: http://bugs.scribus.net/view.php?id=9179 A Renderelő keret állományait (`100_latex.xml, 200_gnuplot.xml, 500_povray.xml`)  a `/share/editorconfig` mappába kell rakni és felülírni az ott található állományokat vele
  * Az 1.3.8svn verzióban megjelent néhány új szöveg, ez került fordításra (Igazítás és elosztás ablak).

# 2010-07-06 #
  * Gyorsbillentyűk a főmenüben, ütközések kiköszöbölése
  * Javítások:
    * Print perview: Nyomtatási előnézet → Nyomtatási kép: hagyományosan inkább így fordítják, nem szó szerint
    * Redo: Újra → Ismétlés

# 2010-09-18 #
  * Glif → Betűkészletjel: http://bug.openscope.org/browse/SCRIBUS-3
  * Gépelési hiba: (7&amp;Szövegkeret-kapcsolások megjelenítése)
  * Néhány gyorsbillentyű
  * Néhány PostScript fordítás módosult
  * Norvég (Bokmål) elveszett, pótlás
  * satdialog kontextus fordítása
  * (A python konzol szövegei kikerültek a fordítófájlból)

# 2010-11-17 #
  * Csak 2-3 apró változás, amit az angolban javítottak, magyarban semmi új.
  * A hivatalos dokumentációban frissült a fordítási útmutató. Így még egy valami fordításra került: a sablonok. 1.3.9-es fordítás beküldve: http://bugs.scribus.net/view.php?id=9498

# 2011-01-11 #
Barta Károly (brtkr) hibajelzései: http://brtkr.blogspot.com/2010/05/scribus-magyar-forditasa-kapcsan.html és http://bug.openscope.org/browse/SCRIBUS-5

Több olyan javaslat is van van, amelyet előbb az angol eredetibe kellene elvégezni, utána kerülhet át a magyarba. Másoknak is vannak már ilyen javaslataik: http://wiki.scribus.net/canvas/Discussion:_Scribus_UI/usability_improvements

  1. Tulajdonságok párbeszédablak
    * Színek: Átlátszóság beállítások → Átlátszóság beállítása ▹ OK
    * Színek: Átlátszatlanság → Mértéke (De: Ha az átlátszóság mértéke 0%, akkor nem látszik át, tehát teljesen fede. Ezért inkább „Telíteség mértéke”.) ▹ Az „Opacity” minimum 13× fordul elő a felületen. Hogy mi a helyes fordítása, az lehet vita tárgya. InDesign: Áttetszőség, vagy Opacitás. Más szabad szoftverekben a fordítások: http://en.hu.open-tran.eu/suggest/Opacity Viszont a megnevezések átstrukturálását, először az angolban kellene véghezvinni: Áttetszőség > mérték:, szűrő:
    * Színek: Szemcsézés módja → Szűrője ▹ A „Blend Mode” 5× fordul elő a felületen. Már nem emlékszem, hogy miért került így a szótárba: http://wiki.scribus.net/canvas/Glossary_of_technical_terms_used_in_Scribus_and_its_translations Most az Inscape-ben „Keverési mód” áll, erre javítom mindenhol.
    * X, Y, Z: X, Y, Z → Koordináták ▹ OK, ez belefér, habár többről van itt szó, mint csupán pozíciókról.
  1. Mentés PDF-ként párbeszédablak
> > Megjegyzés: Szerintem sokkal jobb, ha először a mozaikszót írjuk és utána zárójelben a célt. A DTP-szakember a mozaikszó alapján azonnal tudja, mit kell beállítania, a kezdők a körülírást jobban értik.
    * Szín–Általános–Célterület: Nyomtatás → CMYK (nyomtatás vagy nyomda) ▹ Teljesen megértem mire gondolsz. Itt a „Screen / Web”, „Printer”, „Grayscale” szavak állnak. Először az angolban.
    * Szín–Általános–Célterület: Képernyő / web → RGB (képernyőre) ▹ -||-
    * Szín–Általános–Célterület: Szürkeárnyalatos → Gray (szürkeárnyalatos) ▹ -||-
  1. Összegyűjtés kiírásra – Válasszon egy könyvtárat párbeszédablak
> > Megjegyzés: Maga az SLA lesz tömörítve és nem maga a teljes könyvtár. Nem ágyazzuk be a színprofilt, hanem a fájlokat mellékeljük, kimásoljuk a könyvtárba. Nem ágyazzuk be a fontokat, hanem kimásoljuk a könyvtárba. Az „I vagyunk:” vagy valami rövid kifejezés utal arra, hogy az ado könyvtárban vagyunk, és nem „Belenéz:”, ami értelmetlen vagy valami hosszabb, pl. „Ebbe a könyvtárba:”.
    * Fájl tömörítése → Scribus-fájl tömörítése ▹ A „Compress File” fordítása, marad. Először az angolban.
    * Színprofilok beágyazása → Színprofilfájlok mellékelése ▹ OK
    * Betűkészletek beágyazása → Fontok mellékelése ▹ OK, de a „betűkészlet” marad, mert az a korrekt fordítás.
    * Files of type: → Fájltípus: ▹ Sajnos ez nem fordítható, ismert Nokia-eredetű hiba: http://bugs.scribus.net/view.php?id=9179#c24112
    * Choose → Kiválaszt ▹ -||-
    * Cancel → Mégse ▹ -||-
    * Look in: → I vagyunk: ▹ -||-
  1. Menüsor
> > Megjegyzés: Leíró parancs keretbe szúrása: Igazából „Leíró nyelvi szöveg(rész) raszterizálása (átalakítása) képkeretbe”. Renderelő keret beszúrása = Leképező keret beszúrása. A természetes törtvonal sokkal érthetőbb kifejezés. Nem idézetet szúrunk be, hanem idézőjel formák közül egyet. Mesteroldallá alakítása: mindenhol birtokviszony van, ti. az oldalé. Helyes, hogy a két utolsó nem birtokviszonyban van, mert ezek az oldal elemeinek viszonyára utalnak és nem magára az oldalra. Távolságmérések menüpontra előugró ablak felirata: Távolságok, így értelmesebb.
    * Beszúrás: Renderelő keret beszúrása → Leíró parancs keretbe szúrása ▹ Ez egyszerűen hosszú. A „render frame”, „rendering” sokszor előfordul. A „Leképező keret”, „leképezés” tetszik, de a renderelés is meghonosodott kifejezés. Melyik a jobb?
    * Beszúrás–Karakter: Solidus → Természetes törtvonal ▹ Egy referenciát tudnál adni, ami mutatja, hogy ezt így szokás fordítani?
    * Beszúrás: Idézet → Idézőjel ▹ OK
    * Oldal: Mesteroldallá alakítás → Mesteroldallá alakítása ▹ Marad így. Akkor lehetne, ha így állna: „Oldal mesteroldallá alakítása”
    * Ablak: Kaszkád → Lépcsőzetes ▹ OK
    * Ablak: MértéKkegységek → Távolságmérések ▹ OK. Nagyszerű ötlet! Egyes számban fordítom: Távolságmérés
  1. Figyelmeztetés felugró ablak
    * Save → Mentés ▹ Fentebb már jelzett ismert hiba
    * Discard → Elvetés ▹ -||-
    * Cancel → Mégse ▹ -||-
  1. Szövegszerkesztő Figyelmeztetés ablak
    * Yes → Igen ▹ -||-
    * No → Nem ▹ -||-
    * Cancel → Mégse ▹ -||-
  1. Szín szerkesztése párbeszédablak
> > Megjegyzés: Kikevert szín nem biztos, hogy ez jó lenne ide, de kétségtelen ez a kifejezés mindenki számára érthetőbb.
    * Szín modell → Színmodell ▹ OK
    * Direkt szín → Kikevert szín ▹ Tudtom szerint a „direkt szín” a meghonosodott magyar kifejezés, pl. az Adobe termékekben ez szerepel.
  1. Sorköz vagy sortávolság
> > A sorköz az a rés, ami a két sor közöi kihagyás; gap. Ennek mértéke általában 10-40%-a a betűméretnek. A sortávolság a sorok alapvonalainak egymástól való távolsága. Az i beállíto érték ezt jelenti, és nem a rést. Ezért i a helyes kifejezés a sortávolság. Tehát egy 10/14pt méretezés esetén a sorköz csak 4pt. (I nem említem a font metrikáját, ami kissé módosíthatja az értékeket.) ▹ OK, javítva mindenhol.
  1. JavaScript szerkesztése párbeszédablak
    * A Hozzáadás… gombra előjövő ablak felirat: Új parancsfájl → Új parancs Megjegyzés: Az utasítás a Scribus-dokumentumon belül kerül letárolásra/szerkesztésre, ezért ez csak parancs és nem parancsfájl. ▹ Teljesen értem, világos. „Új utasítás” lett.
    * A megírt parancs mentése fájlba ablak felirata: . → Parancs fájlba mentése ▹ Nem megoldható, nincs ilyen fordítási lehetőség. Angolban kellene jelezni.
    * Importálandó parancs fájlból betöltése ablak felirata: . → Parancsfájl importálása ▹ Nem megoldható, nincs ilyen. Angolban kellene jelezni.
> > Megjegyzés: Így lenne helyes nyelvtanilag.
  1. Vonalkód beszúrása párbeszédablak
    * Üreshely biztosítása → Üres hely biztosítása ▹ OK
    * Válasszon vonalkód típust → Válasszon vonalkódtípust ▹ OK
  1. Alapbeállítások párbeszédablak
    * Eszközök–Szöveg: A mintaszöveget lehetne-e három vagy négy sorba tördelni? Ugyanis nagyobb fokozatban a vége már nem látszik. ▹ De. Ez megoldja egyelőre a problémát. Majd ha megcsinálják itt az automatikus sortörést, akkor viszállítjuk egysorosra. OK.
    * Betűkészletek: Betűkészlet helyeesítés → Fontok helyeesítése ▹ A „betűkészlet” a font magyar megfelelője. Ez marad így.
    * Nyomtató: Direkt színek nyomdai alapszínekké alakítása → Kikevert színek nyomdai alapszínekké alakítása ▹ Fentebb már tárgyaltuk.
    * Külső eszközök: Renderelő keretek → Leíró nyelvi keretek ▹ Fentebb már szó volt róla.
    * Külső eszközök: Beállítások → Leíró nyelvi programok ▹ Fentebb már szó volt róla.
    * Külső eszközök: Felderítés → Ajánlás Megjegyzés: Felderítésre felderíti az összes lehetőséget és listázza azokat. I nem ez történik. Felderíti a programokat és egyet beír, azaz ajánl egy külső programot. A felhasználó már csak azt az egyet látja, noha van más lehetőség is. A felderítés erősen katonai szó. ▹ OK

# 2011-02-20 #
  * Renderelő keret → Leképező keret: http://bug.openscope.org/browse/SCRIBUS-5

# 2011-03-08 #
  * Néhány új szöveg. Meglévőkön nem történt módosítás.

# 2011-03-28 #
  * Néhány új "UndoManager" szöveg, mely az 1.4rc3-ban jelent meg ([r16521](https://code.google.com/p/scribus-hu/source/detail?r=16521))
  * 2-3 elgépelés javítása.

# 2011-09-26 #
  * Egybeírások: képeffektus, képtulajdonságok, oldaltulajdonságok, szövegmező, ellenőrzőösszeg, vonalszín, képtípus, forrásdokumentum. lencseeffektus, útvonaleszközök, körvonalszín, médiaméret, stílusdefiníció, stíluskezelő.
  * Néhány javítás: oszlop > hasáb, üres hely > térköz, szöveg szerkesztése > szövegszerkesztő

# 2011-12-14 #
  * Inkscape inspirációk színkezelés terén:
    * érzékelt (Perceptual) -> érzékelési,
    * fekete szín kiegyenlítés -> feketeszín-kompenzáció (+Adobe CS)

# 2011-12-22 #
  * Inkscape inspirációk:
    * Fill Rule: Kitöltő szabály -> Kitöltési szabály
    * Even-Odd: "Páratlan - páros" -> Váltakozó

# 2012-01-07 #
  * [Néhány kifejezés fordítás nélkül maradt az 1.4 kiadásban](http://bugs.scribus.net/view.php?id=10489), a helyesírás ellenőrzőre vonatkozó hibaüzenet, a vonalzó beállításai.
  * Egy-két javítás a Rövid szavak beszúrásánál.
  * Helyesírás
A pontos különbségeket [lásd itt](http://bugs.scribus.net/file_download.php?file_id=5607&type=bug).