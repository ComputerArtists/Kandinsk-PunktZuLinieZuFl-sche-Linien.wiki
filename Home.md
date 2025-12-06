Welcome to the Kandinsk-PunktZuLinieZuFl-sche-Linien wiki!

# Kandinsk-PunktZuLinieZuFl-sche-Linien
Eine KI erzeugte Sammlung von Processing Scripte für Kandinskys Punkt->Linie->Fläsche Linien
Generative Linien- und Formexperimente in Processing

Dieses Projekt enthält mehrere Processing-Skripte, die verschiedene Arten generativer Grafik explorieren.
Alle Beispiele bauen auf einfachen geometrischen Grundprinzipien auf und erweitern diese um:

zufällige Parameter

farbbasierte Kodierung

Winkel- oder Krümmungsanalyse

experimentelle Liniengeometrie (Bezierkurven, Segmente, Formen)

Die Skripte sind modular und lassen sich beliebig kombinieren.

## 1. Horizontale, diagonale und gebogene Linien
Grundlegende Varianten

Zufällige horizontale Linien

Horizontale und diagonale Linien

Gebogene Linien (Beziers)

Diese Skripte erzeugen einfache lineare oder gekrümmte Formen mit variabler Position, Länge und Stärke.
Sie eignen sich als Einstieg in generative 2D-Grafik.

Horizontale bei Wassily Kandinsky:

[Grundlagen der Gestaltung und ihre Wirkung - TH OWL](https://www.th-owl.de/elsa/download/3689/3690/Bachelorarbeit_Kicinski.pdf)

[Wassily Kandinsky und die Malerei des russischen Symbolismus in](https://edoc.ub.uni-muenchen.de/7973/1/Niemeyer-Wasserer_Natascha.pdf)

[Punkt – Linie – Fläche in: Musikalische Schreibszenen - Brill](https://brill.com/edcollchap-oa/book/9783846767146/BP000025.xml?srsltid=AfmBOoouWNGsz_W0OZ-_zRiC2ZMZLJdO_0eZVxyURp2Nvw2qXWf1b77B)

Diagonale bei Wassily Kandinsky:

[Der synthetische Gestaltungsprozess:](https://archiv.ub.uni-heidelberg.de/artdok/7345/1/AlAzzam_Der%20synthetische%20Gestaltungsprozess__2021.pdf)

[Wassily Kandinsky (1866-1944) - eLiechtensteinensia](https://www.eliechtensteinensia.li/viewer/api/v1/records/000468587/files/images/00000069_A.tif/full.pdf?divID=LOG_0000)

[Master-Thesis Studiengang Gestaltung Thema: Punkt, Linie, Fläche](https://libdoc.fh-zwickau.de/opus4/files/15905/IsabelVioletDrobisch-MasterThesis.pdf)

Krümmung bei Wassily Kandinsky:

[Kosmologie und Kunst](https://www.hep.physik.uni-siegen.de/~grupen/kuko14.pdf)

[Theosophie, Kosmologie, Geometrie](https://archiv.ub.uni-heidelberg.de/artdok/5528/1/Schmidt_Steffes_Theosophie_Kosmologie_Geometrie_2016.pdf)

[Das Unscheinbare: Phänomenologische Beschreibungen von ...](https://d-nb.info/1077700555/34)

Generative Kunst:

[Positionen 99 – Generative Kunst](https://library.positionen.berlin/secure/Pos99/Goh_99.pdf)

[Generative KI und die Künste: Eine kulturtheoretische Perspektive](https://www.merz-akademie.de/wp-content/uploads/Generative_KI.pdf)

[KI - Kunst - Bildung. Wie komplexe algorithmische Systeme das ...](https://www.pedocs.de/volltexte/2023/26362/pdf/Ahlborn_2023_KI_Kunst_Bildung.pdf)

## 2. Winkelbasierte Farbgebung der Linien

Ein erweitertes Script berechnet den Winkel jeder Linie mittels atan2() und ordnet eine Farbe zu:

0°–70° → Gelb/Orange

70°–120° → Rot/Violett

120°–180° → Blau

Dies erzeugt ein farbcodiertes Linienfeld, das visuell die Orientierung der Linien sichtbar macht.
Die Logik funktioniert sowohl für gerade als auch für gekrümmte Linien (bezogen auf Start–Ende).

Farbkodierung:

[Farbcode DIN 47100 de](https://www.lapp.ch/file/73/CMS/Downloads/farbcode-din-47100-de.pdf)

[Farbkodierung FAR Laborarmaturen nach EN 13792:2002](https://www.uni-muenster.de/imperia/md/content/chemie_ac/service/praktikumsorganisation/farbkodierung.pdf)

[ARBEITSHEFT FARBE - Kunst Realschule](https://www.kunst.realschule.bayern.de/fileadmin/user_upload/kunst_rs/3_Bildnerische_Praxis/Gestaltungselemente_und_-prinzipien/AH_Farbe_L.pdf)

Orientierung in der Kunst:

[Die Kunst der Orientierung - Max-Planck-Gesellschaft](https://www.mpg.de/13547516/W005_Kultur_Gesellschaft_074-079.pdf)

[NULLpUNkt Der OrIeNtIerUNg - Kunststiftung DZ BANK](https://kunststiftungdzbank.de/wp-content/uploads/2023/07/2019_Bros_Nullpunkt.pdf)

[Bildorientierung und Kunstpädagogik - Kunst und Kunstunterricht](https://www.kunstlinks.de/material/peez/2007-09-niehoff.pdf)

Logik in der Kunst:

[Von der Schönheit der Kunst der Logik - OPUS - Universität Augsburg](https://opus.bibliothek.uni-augsburg.de/opus4/files/110817/ReinheitderlogischenKunstGesamt.pdf)

[Logik, Ästhetik und Ethik des Designs 250603 - Uni Vechta](https://www.uni-vechta.de/fileadmin/user_upload/Designpaedagogik/Aktuelles/Logik__AEsthetik_und_Ethik_des_Designs_250603.pdf)

[MARTINA HESSLER, DIETER MERSCH (HG.) - Logik des Bildlichen](http://genealogy-of-media-thinking.net/wp-content/uploads/2013/06/SK0001.pdf)

Mathematik Krümmunung:

[Zugänge zum Krümmungsbegriff](https://www.mathematik.uni-marburg.de/~tbauer/2015-Kruemmungsbegriff.pdf)

[Elementare Krümmungskonzepte in Mathematik und Physik](https://www.math.uni-tuebingen.de/de/forschung/maphy/personen/ehemalige/christianhainzl/skript17-05.pdf)

[Krümmungsverhalten einer Funktion](https://matheportal.com/wp-content/uploads/2015/10/krc3bcmmungsverhalten-einer-funktion.pdf)

## 3. Formen nach Farbkategorien

Ein weiteres Script generiert:

Dreiecke in Gelbtönen

Quadrate in Rottönen

Kreise in Blautönen

Jede Form wird zufällig platziert und erhält zufällige Größe sowie leicht variierende Farbwerte.
Die Anzahl der Formen ist variabel.

Dieses Skript eignet sich als Grundlage für generative Poster, Muster oder Kompositionen.

Formen in der Kunst:

[Die Bedeutung der Grundformen](https://www.hs-augsburg.de/~brownfox/brownfox_dokumente/Typo_1/Formelemente_Bedeutung.pdf)

[Form- und Strukturanalyse](https://www.integrale-kunstpaedagogik.de/assets/ikp_kwm_8_kwm_form_struktur_2015.pdf)

[Form als Mittel der künstler.Aneignung](https://www.bildung.uni-siegen.de/mitarbeiter/fichtner/dokumente/deutsch/form_als_mittel_der_kuenstlerischen_aneignung_der_welt_1989.pdf)

Formen in der Geometrie:

[Alle geometrischen Formen in der Übersicht einfach erklärt + PDF](https://www.gostudent.org/de-de/blog/geometrische-formen)

[Formelsammlung Geometrie](https://www.fersch.de/pdfdoc/Formelsammlung_Geometrie.pdf)

[Geometrie – Formen und Figuren](https://c.wgr.de/d/b8d0357b6e7fa7effd20627ea03098d29575b46094f1dc78fd9ca7375cb52f83.pdf/121296_geometrie.pdf)

Einführung in die Toplogie:

[Einführung in die Topologie](https://agag-mschulze.math.rptu.de/teaching/19S-Topo/download/Gathmann+-+Einfuhrung+in+die+Topologie.pdf)

[Einführung in die Geometrie und Topologie - GitHub Pages](https://kesslermaximilian.github.io/GeometrieUndTopologie/2021_Topologie.pdf)

[Einführung in die Topologie Mohamed Barakat](https://algebra.mathematik.uni-siegen.de/barakat/Lehre/SS12/Topologie/Skript/Topologie.pdf)

KI gestützte Bild-Komposition:

[KI UND BILDENDE KUNST - Stiftung Kunstfonds](https://www.kunstfonds.de/fileadmin/user_upload/Kunstfonds/Abbildungen/Publikationen/Studien/KI24/KF_Studie_KI_und_Bildende_Kunst.pdf)

[Masterarbeit - hdm-stuttgart-curdt](https://curdt.home.hdm-stuttgart.de/PDF/Schaffer%20MT.pdf)

[Leitfaden zur Erstellung und Nutzung von KI-Bildern im ...](https://cdn.martha-maria.de/fileadmin/user_upload/Diakoniewerk/PDF/Erstellung_und_Nutzung_von_KI-Bildern.1733326412.pdf)

## 4. Farbgebung von Kurven nach lokaler Krümmung

Das komplexeste Skript erzeugt Bezierkurven, zerlegt sie in viele kleine Segmente und berechnet für jedes Segment die lokale Tangentenrichtung.

Jedes Segment erhält eine eigene Farbe:

schwache Krümmung → Gelb/Orange

mittlere Krümmung → Rot/Violett

starke Krümmung → Blau

Dies ergibt einen Farbverlauf entlang der Linie, der die innere Dynamik der Kurve sichtbar macht.
Das Ergebnis erinnert an Strömungsdiagramme, Magnetfeldlinien oder topografische Gradienten.

Einführung Bezierkurven:

[Bézierkurven 1: Konstruktion eines (kubischen) Bézierkurvenstücks ...](https://www2.mathematik.hu-berlin.de/~filler/didagla/dateien/Bezierkurven_Anleitung.pdf)

[11. Darstellung von Kurven und Flächen Bézier–Kurven.](https://www.math.uni-hamburg.de/home/oberle/approx-13/Skript/approx11.pdf)

[Baoswan Dzung Wong: Bézierkurven: gezeichnet und gerechnet](https://dmk.vsmp.ch/MediaInterface/get/igzdstmcxxcdpjd/04021-3-dzung-bezierkurven.pdf?_ts=1544369030476)

Einführung Tangentenrichtung:

[Tangente und Normale von außen - Ernst Klett Verlag](https://www.klett.de/inhalt/media_fast_path/32/735310_Analysis_Tangente.pdf)

[Tangente an eine Kurve - DK4EK - Wolfgang Kippels](https://dk4ek.de/lib/exe/fetch.php/tangente.pdf)

[1. Tangentengleichung bestimmen Eine Tangente ist eine Gerade ...](https://www.schullv.de/resources/PDF/6193MQYMY09O7VHJJT.pdf)

Farbe und Krümung in der Kunst:

[Information zur Gestaltung mit Farbe - deutsches-farbenzentrum.de](https://www.deutsches-farbenzentrum.de/wp-content/themes/dfz/pdf/Farbe_und_Design_87_39-40.pdf)

[FARBE als Gestaltungsmittel in der Bildenden Kunst - Michael Reuter](http://www.michael-reuter.de/viti/Heft.pdf)

[MODELL EINER WERKBETRACHTUNG MALEREI](https://m-joachim.de/Schule/Daten/Modmal.pdf)

Dynamik in der Kunst:

[Die Dynamik als Stilmittel der bildenden Kunst - Juliana Do](http://www.julianado.com/uploads/5/4/5/6/54562371/do_ap_102_s_45_47.pdf)

[Die Dynamisierung der Kunst im 20.Jahrhundert - Kugelbahn.ch](https://www.kugelbahn.ch/Dynami_d.pdf)

[Von der Couch zum Tanz: Die Dynamik im Bild - ohne Worte ...](https://www.lptw.de/archiv/vortrag/2006/titze-doris-die-dynamik-im-bild-lindauer-psychotherapiewochen2006.pdf)

## 5. Technische Hinweise

Die Skripte funktionieren in Processing 3.x und 4.x.

Alle Farbwerte sind in RGB definiert.

Transparenz (Alpha) kann angepasst werden.

Für hochauflösende Renderings kann size() entsprechend vergrößert oder saveFrame() genutzt werden.

Die Parameter

Anzahl der Linien

Anzahl der Formen

Kontrollpunktstärke

Segmentierung
lassen sich beliebig anpassen, um komplexere oder subtilere visuelle Strukturen zu erzeugen.

## 6. Mögliche Erweiterungen

animierte Entstehung der Linien

Export als SVG oder PDF
