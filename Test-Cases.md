# Manuelle Tests

| Titel               | Security: Konfigurationsdateien sollen vom Web-Server nicht preisgegeben werden                 |
|---------------------|-------------------------------------------------------------------------------------------------|
| ID                  | M-01                                                                                            |
| Testbeschreibung    | Security-Test, der sicherstellen soll, dass niemand unbefugtes Zugriff auf die Konfigurationsdateien hat.                                       |
| Voraussetzungen     | Der Webserver muss gestartet sein. Weiterhin muss die Anwendung über eine URL erreichbar sein.  |
| Testschritte        | 1. Webbrowser öffnen <br> 2. URL der Anwendung eingeben und sicherstellen, dass die Startseite angezeigt wird <br> 3. An die URL `/.env` anhängen und Enter drücken                                 |
| Erwartetes Ergebnis | Der Inhalt der `.env`-Datei darf weder angezeigt noch darf die Datei zum Download angeboten werden.                                  |
| Testergebnisse      | Negativ: Die `.env`-Datei wird zum Download angeboten               |
| Konsequenz          | [Issue #35](https://github.com/sqe-galerie/bildergalerie/issues/35) wurde erstellt    |
| Erstellungsdatum    | 20.01.2018                                                       |
| Ausführungsdatum    | 20.01.2018 |
| Ausgeführt von      | Felix                                      |

| Titel               | Performance: Initiale Page Load Time                                                            |
|---------------------|-------------------------------------------------------------------------------------------------|
| ID                  | M-02                                                                 |
| Testbeschreibung    | Mithilfe von [WebPagetest](https://www.webpagetest.org) die initiale Ladezeit der Anwendung analysieren     |
| Voraussetzungen     | Die Anwendung muss öffentlich erreichbar sein. Hierfür nutzen wir unsere Demo-Instanz unter http://demo.hildes-bildergalerie.de  |
| Testschritte        | 1. Sicherstellen, dass unsere Anwendung auf der Demo-Instanz erreichbar ist, indem die URL demo.hildes-bildergalerie.de in einem Browser geöffnet wird <br> 2. [WebPagetest](https://www.webpagetest.org) aufrufen <br> 3. Die URL der Demo-Instanz in das Eingabefeld eingeben <br> 3. Auf "Start-Test" klicken<br> 4. Warten bis Testergebnisse angezeigt werden <br> 5. Load Time auslesen <br> 6. Waterfall Diagramm anschauen und potenzielle Verbesserungsmöglichkeiten identifizieren 6. Link zum Ergebnis notieren   |
| Erwartetes Ergebnis | Die Load Time ist unter 3 Sekunden                                |
| Testergebnisse      | Negativ: Load Time ist 3,5s.<br> Mögliche Ursache: Es werden zu viele Ausstellungen gleichzeitig angezeigt. Hängt zusammen mit Issue XY. [Analyse](https://www.webpagetest.org/result/180301_TV_d8a36b1c3ec1b3b5ef4d7e1bc40f5f20/)|
| Konsequenz          | Verlinktes Issue beheben. Danach den Test erneut ausführen           |
| Erstellungsdatum    | 01.03.2018                                                       |
| Ausführungsdatum    | 01.03.2018 |
| Ausgeführt von      | Felix                                                 |

| Titel               | Funktionaler-Test: Anzahl Ausstellungen auf Startseite                                          |
|---------------------|-------------------------------------------------------------------------------------------------|
| ID                  | M-03                                                                 |
| Testbeschreibung    | Auf der Startseite sollen maximal drei Ausstellungen angezeigt werden                           |
| Voraussetzungen     |  Der Webserver muss gestartet sein. Weiterhin muss die Anwendung über eine URL erreichbar sein. Es müssen mindestens 4 Ausstellungen vorhanden sein, zu denen mind. 1 Bild gehört.                      |
| Testschritte        | 1. Webbrowser öffnen <br> 2. URL der Anwendung eingeben und sicherstellen, dass die Startseite angezeigt wird <br> 3. Zählen, wie viele Ausstellungen auf der Startseite untereinander angezeigt werden                |
| Erwartetes Ergebnis | Es werden drei Ausstellungen angezeigt                                      |
| Testergebnisse      | Negativ: Es werden *alle* vorhandenen Ausstellungen angezeigt.       |
| Konsequenz          | [Issue #68](https://github.com/sqe-galerie/bildergalerie/issues/68) wurde erstellt.             |
| Erstellungsdatum    | 20.01.2018                                                  |
| Ausführungsdatum    | 01.03.2018 |
| Ausgeführt von      | Felix                                               |

| Titel               | Funktionaler-Test: Hinzufügen von Gemälden über Drag n Drop                                   |
|---------------------|-------------------------------------------------------------------------------------------------|
| ID                  | M-04                                                               |
| Testbeschreibung    | Hinzufügen eines neuen Gemäldes über die Drag n Drop Funktion                           |
| Voraussetzungen     | Login mit Backend User                                        |
| Testschritte        | 1. Zum Menüpunkt "Backend" wechseln <br> 2.	Tab "Gemälde" klicken <br> Bilddatei auf das "Datei auswählen oder reinziehen" Feld ziehen                       |
| Erwartetes Ergebnis | Hochgeladenes Bild wird unter "Lose Gemälde" gelistet              |
| Testergebnisse      | Positiv: Hochgeladenes Bild wird unter dem Punkt lose Gemälde gelistet und kann weiter bearbeitet werden |
| Konsequenz          |                     |
| Erstellungsdatum    | 14.01.2018 von Philipp                                      |
| Ausführungsdatum    | 21.01.2018  |
| Ausgeführt von      | Philipp                              |


| Titel               | Funktionaler-Test: Loses Gemälde zu Ausstellung hinzufügen                    |
|---------------------|-------------------------------------------------------------------------------------------------|
| ID                  | M-05                                                               |
| Testbeschreibung    | Hinzufügen eines Gemäldes zu einer Ausstellung                           |
| Voraussetzungen     | Login mit Backend User, Loses Gemälde wurde hochgeladen                       |
| Testschritte        | 1.	Zum Menüpunkt "Backend" wechseln<br>2.	Tab "Gemälde" klicken<br>3.	Auf loses Gemälde unter Punkt "Lose Gemälde" klicken<br>4.	Schlagwörter, Titel, Material/Technik, Beschreibung eingeben<br> 5. Bei "Ausstellung" im Dropdown eine oder mehrere Ausstellungen auswählen. <br> 6. "Speichern" Button klicken |
| Erwartetes Ergebnis | Gemälde wird in allen gewählten Ausstellungen angezeigt         |
| Testergebnisse      | Positiv: Geändertes Gemälde wird korrekt auf allen gewählten Ausstellungsseiten angezeigt  |
| Konsequenz          |                     |
| Erstellungsdatum    | 14.01.2018 von Philipp                                      |
| Ausführungsdatum    | 21.01.2018  |
| Ausgeführt von      | Philipp                              |





# Bereits automatisierte Test Cases

## Backend

| Titel               | E2E: Ausstellung anlegen                                                            |
|---------------------|-------------------------------------------------------------------------------------------------|
| ID                  | A-01                                                               |
| Testbeschreibung    | Über das Backend eine neue Ausstellung anlegen                           |
| Voraussetzungen     | Login mit Backend User                                              |
| Testschritte        | 1. Zum Menüpunkt "Backend" wechseln <br> 2. Tab "Ausstellungen" klicken <br> 3. Button "Neue Ausstellung hinzufügen" klicken <br> 4. In Dialog Titel und Beschreibung der Ausstellung eingeben <br> 5 Button "Ausstellung hinzufügen" klicken                          |
| Erwartetes Ergebnis | Neue Ausstellung wird erstellt und auf der Übersicht aller Ausstellungen angezeigt                                           |
| Testergebnisse      | siehe Travis |
| Konsequenz          |                     |
| Erstellungsdatum    | 14.01.2018 von Philipp                                      |
| Ausführungsdatum    | siehe Travis |
| Ausgeführt von      | siehe Travis                              |

| Titel               | E2E: Löschen einer Ausstellung                                                           |
|---------------------|-------------------------------------------------------------------------------------------------|
| ID                  | A-02                                                               |
| Testbeschreibung    | Über das Backend eine existierende Ausstellung löschen                           |
| Voraussetzungen     | Login mit Backend User; Eine Ausstellung wurde angelegt                                         |
| Testschritte        | 1. Zum Menüpunkt "Backend" wechseln <br> 2. Tab "Ausstellungen" klicken <br> 3. X Button in Zeile der zu löschenden Ausstellung klicken <br> 3. Löschen der Ausstellung bestätigen                        |
| Erwartetes Ergebnis | Ausstellung wird aus der Liste der Ausstellungen entfernt, Bilder der Ausstellung bleiben im System erhalten.                                          |
| Testergebnisse      | siehe Travis |
| Konsequenz          |                     |
| Erstellungsdatum    | 14.01.2018 von Philipp                                      |
| Ausführungsdatum    | siehe Travis |
| Ausgeführt von      | siehe Travis                              |


| Titel               | E2E: Ausstellungsdaten ändern                                                       |
|---------------------|-------------------------------------------------------------------------------------------------|
| ID                  | A-03                                                               |
| Testbeschreibung    | Über das Backend Daten einer Ausstellung ändern                           |
| Voraussetzungen     | Login mit Backend User; Eine Ausstellung wurde angelegt                                         |
| Testschritte        | 1. Zum Menüpunkt ‚Backend‘ wechseln <br> 2.	Tab ‚Ausstellungen‘ klicken <br> 3.	Stift Button in der Spalte Titel/Thema der Ausstellung klicken, die geändert werden soll <br> 4. Daten (Titel/Thema, Beschreibung) in Popup ändern <br> 5. "Änderungen speichern" klicken um Änderungen zu übernehmen                       |
| Erwartetes Ergebnis | Geänderte Ausstellungsdaten werden auf Übersicht im Backend und unter dem Menüpunkt "Gemälde" -> "Ausstellungen" geändert                                          |
| Testergebnisse      | siehe Travis |
| Konsequenz          |                     |
| Erstellungsdatum    | 14.01.2018 von Philipp                                      |
| Ausführungsdatum    | siehe Travis |
| Ausgeführt von      | siehe Travis                              |


| Titel               | E2E: Hinzufügen von Gemälden über das "Bild hinzufügen"-Formular                                |
|---------------------|-------------------------------------------------------------------------------------------------|
| ID                  | A-04                                                               |
| Testbeschreibung    | Hochladen eines Gemäldes während der Erstellung eins neuen Gemäldes im System  |
| Voraussetzungen     | Login mit Backend User                                        |
| Testschritte        | 1. Zum Menüpunkt "Backend" wechseln<br>2. Tab "Gemälde" klicken<br>3. "Neues Gemälde hinzufügen" Button klicken<br>Über "Datei auswählen" Button Bilddatei hochladen<br>4. Einen Titel in das Input-Feld eintragen<br>5. Auf den "+"-Button klicken und eine neue Ausstellung hinzufügen ODER eine existierende Ausstellung auswählen<br> 5. In das Eingabefeld "Material/Technik" z.B. "Acryl" eintragen 6. Auf "Speichern" klicken                |
| Erwartetes Ergebnis | Die Erfolgsmeldung "Das Bild wurde erfolgreich hinzugefügt." wird angezeigt.                                         |
| Testergebnisse      | siehe Travis |
| Konsequenz          |                     |
| Erstellungsdatum    | 14.01.2018 von Philipp                                      |
| Ausführungsdatum    | siehe Travis |
| Ausgeführt von      | siehe Travis                              |


# Template

| Titel               | E2E: Titel des Testfalls                                                                        |
|---------------------|-------------------------------------------------------------------------------------------------|
| ID                  | eindeutige Nummer des Testfalls                                                                 |
| Testbeschreibung    | Kurzbeschreibung des Testfalls                                                                  |
| Voraussetzungen     | Voraussetzungen für die Testausführung                                                          |
| Testschritte        | Auflistung der einzelnen Testschritte zur Ausführung der Tests                                  |
| Erwartetes Ergebnis | Ergebnis, das bei Testdurchlauf erwartet wird                                                   |
| Testergebnisse      | [Positiv\|Negativ] Ergebnisse des Testdurchlaufs, sofern es sich um einen manuellen Test handelt|
| Konsequenz          | Konsequenz bzw. nächste Schritte, falls das Ergebnis negativ war                                |
| Erstellungsdatum    | Datum, an dem der Testfall erstellt wurde                                                       |
| Ausführungsdatum    | Datum, an dem der Test zuletzt ausgeführt wurde, sofern es sich um einen manuellen Test handelt |
| Ausgeführt von      | Person, die den Testfall zuletzt ausgeführt hat                                                 |