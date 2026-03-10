# mechatronika-2026

Mechareonika

Célunk egy letisztult weboldal létrehozása a Mechatronikai cégünk és szolgáltatásaink számára.
Célunk még, hogy ügyfelünk minden fontos dolgot megtudjon a szolgáltatásainkról és cégünkről.
________________________________________
Erősségek
•	Kontrasztos megjelenés.
•	Reszponzivítás.
•	Programozási nyelvek használata.
Újdonságok
•	AOS használata.
•	hover.css használata.
________________________________________
Weboldal

Header
•	Topbar: elérhetőségek (telefon, e-mail) + „Projekt indítása” gomb.
•	Navbar: RoboMech felirat, szolgáltatás, robotika és Integrációk, iparágak, referenciák, rólunk, ajánlatkérés.
Fő rész
•	Szakmai képek , szakmai lead-ek („PLC programozás és vezérlés” és „Ipari robot integráció”).
•	Bekérőlap alweboldalra irányító gombok ( „Projekt egyeztetés” és „Egyeztetés mérnökkel”).
Fő tartalmi blokkok
•	Szolgáltatások: Milyen rendszerekkel dolgozunk (Siemens, Beckhoff, Schneider, Omron) és, hogy mit vállalunk (Új rendszer programozás, Hibakeresés, Optimalizálás, HMI fejlesztés, SCADA integráció). Kártyás elrendezéssel a weboldalon.
•	Robotika: Robot márkák (KUKA, ABB, Fanuc, UR), alkalmazási területek (hegesztés, palettázás, anyagmozgatás, vision).
•	Iparágak: Autóipar, Élelmiszeripar, Logisztika.
•	Gyakori kérdések (FAQ) néhány alweboldalon: időtartamok, retrofit, támogatás.
•	Call to action minden aloldalon a jobb felső részben / hero alatt.
Footer
•	Cég bemutatás, gyors linkek, szolgáltatások felsorolása, kapcsolati adatok, lábléc jogi infó.
________________________________________
Funkciólista

1.	Szolgáltatási leírások – leírja az általunk nyújtott szolgáltatásokat (PLC programozás, Robotika, Iparágak).
2.	Call-to-Action űrlap – „Projekt egyeztetés” egyszerű űrlap (név, cég, e-mail, rövid projektleírás). Küldés → email értesítés a cég címére.
3.	Gyakori kérdések (FAQ)– gyors válaszok a tipikus ügyfélkérdésekre.
4.	Referenciák / esettanulmányok – rövid összefoglalók.
5.	Elérhetőségek és kapcsolati információk – telefonszám, e-mail, cím, „Projekt indítása” gomb.
6.	Reszponzív kialakítás – Bootstrap-alapú rácsok és komponensek.
7.	Animációk – enyhe AOS (fade) animációk.
________________________________________
Feladatmegosztás
•	Projektmenedzser — Sóos Milán
Projekt ütemezése, végső ellenőrzés.
•	UI/UX Designer — mindketten
•	Weboldal arculata (színek: --primary #0B1F3A, --secondary #00C2FF), drótvázak, kártya- és CTA-tervek, HMI-stílusú elemek kialakítása.
•	Frontend fejlesztés — Sóos Milán
HTML szerkezet (szolgaltatas.html, robotika-es-integraciok.html, iparagak.html), Bootstrap komponensek, reszponzív tesztek, AOS animációk integrálása.
•	Űrlapkezelés — Jakab István
Projekt-űrlap e-mail küldésének beállítása (Google Forms).
•	Dokumentáció — Jakab István
Dokumentáció megírása.
•	Tesztelés — Mindketten
•	Böngészők tesztelése (Chrome, Firefox, Edge), mobil eszközök, kontraszt, betűméret.
________________________________________
Technikai megvalósítás
Frontend: HTML5, CSS, (van Bootstrap 5 + AOS animáció).
CSS: projekt stílusok a style.css fájlban (színváltozók --primary / --secondary). A weboldalon nincs komplex CSS írása, mert meglévő fájlok vannak.
JS könyvtárak: Bootstrap bundle, AOS (animációk).
________________________________________
Tesztelés
•	Reszponzív megjelenés: az oldalak mobilon, tableten és desktopon jól jelennek meg (Bootstrap rácsok helyesek).
•	Böngésző kompatibilitás: Chrome, Firefox és Edge.
•	Linkek / CTA-k: minden belső link és „Projekt egyeztetés” gomb működik (átirányítás az ajánlatkérő oldalra).
•	Animációk: AOS animációk működnek.
________________________________________
Fájlok
•	HTML oldalak: szolgaltatas.html, robotika-es-integraciok.html, iparagak.html.
•	style.css (alap stílusok és színváltozók).
•	Rövid használati útmutató: hogyan szerkesszünk tartalmat, hogyan fogadjuk az űrlapokat.
•	Dokumentáció (ez a fájl): projekt összefoglaló + technikai leírás.
________________________________________
Jövőbeli fejlesztési tervek
•	Hírek: Alweboldal a mechatronika legújabb híreire.
•	Kapacitásbővítés: Ha több megrendelés jön, gondoskodni kell ügyfélszolgálatnak a
•	 struktúráról (SLA csomagok).
