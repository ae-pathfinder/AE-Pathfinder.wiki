# 08.10.2025 und 09.10.2025
* Teamfindung und Themenfindung
* Brainstorming Miro

***

# 16.10.2025 
* Kickoff Pathfinder
* Zuteilung Aufgaben 
* Erstellung aller wichtigen Dokumente im Onedrive
* PF Mockupo

***
# 24.10.2025 
* Zuteilung Aufgaben 
* Erstellung aller wichtigen Dokumente im Onedrive

Protokolliert: Huong 
Dauer: 1,5 h
***
# 29.10.2025
* EPK Diagramm
* Demo Frontend Mockup 

Todo:
- EPK Anpassen
- Issues für Frontend und Backend
- Testsystem Diagramm
- Diagramm für Ist Zustand 
-Dokumentation 

Protokolliert: Huong 
Dauer: 2h

***
# 06.11.2025
* Aus Verantstaltung: Dozent will irgendwas mit ? KI ? 
* Demo: Backend "SwaggerIU- Testen von Backend" und Frontend 
* Darstellung Diagrammen EPK, Ist Soll Diagramme
* Anpassungen für Prototypen - > Aus Verantstaltung: Dozent will irgendwas mit ? KI ? 
* Anpassung GLiederung für Dokumentation

Anmerkung von Dozent: - > Aus Verantstaltung: Dozent will irgendwas mit ? KI ? 

ToDO:
-Dokumentation 
* EPK  User Workflow , Soll zustand @Svetlana https://github.com/xGnouHQ/AE-Pathfinder/issues/1
* Ausrollen PF in Testsystem
* Backend und Frontend Kommunikation @Huong @Daniel
* Diagramme -> Einfach
a) EPK  User Workflow , Soll zustand Grob Diagramm @Svetlana https://github.com/xGnouHQ/AE-Pathfinder/issues/1
b) Ist Zustand Grob Diagramm nach Schema https://github.com/xGnouHQ/AE-Pathfinder/issues/1 "ganz unten" @Angela
c) Ist Zustand Matching 1.0, Matching 2.0 @Mercia 
Nur wenn Zeitkapazitäten da  Ist Zustand Matching 3.0 
* "Technisches Diagramm" @Tai
<img width="215" height="286" alt="image" src="https://github.com/user-attachments/assets/44969b00-4a25-4e5e-bcec-d451358f84f0" />

Dauer 3 Stunden 
***
# 12.11.2025

Protokoll: 
1. Eine Komponente von Pathfinder gegen Ende mit ChatGPT gegenprüfen lassen
2. Demo von Daniel und Huong: 
### Frontend
* Login-Page noch nicht am Backend angebunden 
* Matching-Algorithmus im Dashboard noch nicht angebunden
* Stellenportal an Backend angebunden
* Bewerbungsstatus angebunden
* Bug: Mehrfachbewerbung möglich
* alle Daten von den Testdaten konnten gezogen werden
* geschlossene Stellen sollten eigentlich nicht angezeigt werden (Filter einbauen oder Suchen?)
* Funktion, die Ansprechpartner für Stellen herausziehen soll, noch nicht funktionsfähig
* Servicebereichsleiter und Referatsangabe bei Stellenausschreibungen fehlen noch, 
* Merken kann bei Stellen noch nicht entfernt werden
*  Bewerbungen erscheinen bereits auf der Bewerbungsseite
*  Funktion für Löschen der Bewerbung noch einzubauen (im Backend verfügbar)
*  bei Mein Konto werden auch erfolgreich Daten gezogen
*  vergangene Praktika werden über persönliche Daten eingepflegt (funktionsfähig)
*  Interessen noch nicht ans Backend angebunden (aktuelle Benennung: Bevorzugte Abteilungen, Programmierkenntnisse)
*  Dialog funktioniert noch nicht 
*  gemerkte Stellen erscheinen in Meine Liste und können gelöscht werden
*  Nachricht kann in einer Bewerbung erfolgreich verschickt werden
*  in Applikation selbst noch eine Notification-Box bauen?
*  neuer Service musste für Bewerbung geschrieben werden
*  Logout-Button führt nicht zum Login zurück
*  Tags im Frontend noch nicht eingebaut?
*  Bewerbung gelöscht -> Text der Stellenausschreibung nicht mehr angezeigt -> im Frontend anpassen?
### Backend
* für Bewerbung wird noch ein Posting-Controller benötigt 
* ID's der Bewerbungen sind fix
* bei Testdaten mussten ID's selbst gesetzt werden, 
* Matching überarbeitet: Matching-Logik -> je mehr gleiche Tags, desto höher Matching-Score#
* Testdemonstration von Tags (mit Angabe von nwkid und stelleid) funktioniert im Backend
* ERM-Modell nach Anforderungen im Frontend erweitert
3. Mehr Interessen und Tags noch benötigt -> Für Testdaten wird Unterstützung benötigt @Mercia
4.  Soll-Grobdiagramm als EPK und vereinfachtes BPMN und in verschiedenen anderen Versionen erstellt @Svetlana
5.  EPK zu Matching 3.0 noch nicht erstellt
6.  Technisches Diagramm Testsystem erstellt, API noch einbauen? @Tai
7.  Pipeline bauen und Mockup-Tests @Tai
8.  Über Anleitung von Tai probieren, auf die Testumgebung zu kommen

ToDo
* Tai: 
> * Pipeline 
> * Doku Tech Abbildung
* Huong => Frontend Backend Anbindung, Bugs lösen
* Daniel => Backend > Login
* Mercia
** IntelliJ Community Installieren, Remote Repo Clonen => pathfinder-backend-src> data.sql
** MAtching 3.0 Diagramm (nicht dringend)
* Angela Ist-Diagramm Vertikal Anpassen 
* Svetlana & Angela GROB GROB GROb Ist Soll Diagramm
* Svetlana,Daniel,Mercia,Angela => Putty Installieren und Testsystem Konfigurieren  

laufend: **All **=> Dokumentation fertigstellen

Upcomming
Fr. 19.11.2025 Nächstes Meeting ca. 19 Uhr
Fr, 28.10.2025 ⇒ Online 13 Uhr Doku Absprache 
Fr. 19.12.2025 ⇒ Zwischenpräsentation: - Demo - Präsentation
Dauer 2h

***
# 19.11.2025

Aktuelles
* Tai:
> * Aufbau einfacher CI/CD Pipeline
> * Doku bzgl. Testing und Hosting / Deployment geschrieben
* Daniel:
> NachwuchskraftAnhänge Post angepasst -> Muss aber noch überprüft werden
> Login 
* Mercia
> *  IntelliJ Community ist installiert, Remote Repo ausgecheckt => pathfinder-backend-src> data.sql
> * Testdaten wurden erstellt => aber neue Anforderungen dazu aufgetreten. Testdaten werden nochmal angepasst. Klärung mit Daniel. 
> * MAtching 3.0 Diagramm liegt auf dem Shared Memory
* Huong 
> * Korrektur Soll Diagramm 
> * Frontend und Backendkommunikation
> * Bewerbung zurückziehen
> * Matching Score -> auf 50 angepasst das zu wenig Testdaten 
> * Anmeldung Prüfung

* Angela:
> Ist Zustand angepasst
> Doku
* Svetlana:
> Soll Zustand Grob

ToDo
* Tai:
> * Doku-Anpassung -> Test: Ergänzung System- und Lastentests
> * Gesamtarchitekturdiagramm Anpassen (Pfeile etc)
> * Qualitätsmanagement: Eventuell UnitTests - Mockup in CI Pipeline einbauen  , CI Pipeline: nach Build Tests integrieren, 1 BAckend + 1 Frontend 
Komponente für Tests
> * Pipeline Erweitern ? Backend Build pathfinder-backend/src/main/resources/data.sql
* Daniel:
> Testdaten Bug
> DokumentAnhang 
* Mercia
> Testdaten erstmal piano weil System noch nicht steht
> Doku-Anpassung
* Huong
> Login Anbindung und Anpassungen bzgl ID
> Dokumente
> Doku-Anpassung
* Angela:
> Doku-Anpassung
* Svetlana:
> Sehr grob Soll Diagramm, Einleitung
> Soll Diagramm anpassen nach [Huongs Korrektur](https://bcwgruppe-my.sharepoint.com/:u:/r/personal/713721_fom-net_de/Documents/IT%20Projekt/AE_Pathfinder_2025/Abbildungen/PAF_EPK_SOLL/Korrektur/HVKorrektur_PAF_EPK_Bewerbungsprozess_v.2.0.drawio?csf=1&web=1&e=6z0Dle)?csf=1&web=1&e=6z0Dle)

Nächstes Meeting 28.11.

***
# 28.11.2025

Thema:
* Angela
* Mercia
* Svetlana
* Daniel
> - neue Beziehung zwischen Abteilung und Servicebereichsleiter
> - DTO Umstellung
> - Datei Upload, Delete implementiert
> - Wunschabteilung und Interesse werden aus dem Backend geladen
> - neue Felder in Nachwuchskraft Programmieren (Boolean), Programmiersprachen (String)
* Tai
> - Bugfix 
> - 
* Huong
> * Anpassungen: Login Logik, Matching , Interessen und Abteilungen , DokumenteAnhang,   
> * Aktuelle Version in  Testsytem ausgespielt, Probeuser max.mustermann@muenchen.de und pw: pass123
> * [Sequenzdiagramme](https://bcwgruppe-my.sharepoint.com/my?id=%2Fpersonal%2F713721%5Ffom%2Dnet%5Fde%2FDocuments%2FIT%20Projekt%2FAE%5FPathfinder%5F2025%2FAbbildungen%2FSequenz%20Diagramme%20Frontend%20Backend&viewid=73a5ca60%2D9422%2D4bde%2D9e98%2Dcf20458daf94) erstellt: Verdeutlichung Frontend und Backend aufrufe -> ToDo: Drüber schauen und Anpassunge
> * [PAF Excel](https://bcwgruppe-my.sharepoint.com/:x:/r/personal/713721_fom-net_de/Documents/IT%20Projekt/AE_Pathfinder_2025/[AE_Pathfinder.xlsx](https://bcwgruppe-my.sharepoint.com/:x:/r/personal/713721_fom-net_de/Documents/IT%20Projekt/AE_Pathfinder_2025/AE_Pathfinder.xlsx?d=wf10eaae8baff40f18ec5da3dc57c7423&csf=1&web=1&e=PLacui)?d=wf10eaae8baff40f18ec5da3dc57c7423&csf=1&web=1&e=PLacui) Ergänzung von Funktionstest,Usability Test, Systemtest, Anforderung

ToDos:
* All: Doku und PP
* Angela: Funktionstest und Usability
* Mercia: Funktionstest und Usability
* Svetlana: Funktionstest und Usability
* Daniel: Sequnzdiagramme Check
* Tai: Build In Tests in Pipeline einbauen
* Huong: Bugfix Merken

Nächstes Meeting: 12.12
***
# 11.12.2025 
Tai => Tests in Pipeline einbauen
Daniel => Build in Backend Tests
Huong => Build in Frontend Tests, Bugfix Login on going

ToDo: 
* Doku

Dauer: 5 Stunden

***
# 12.12.2025 
ToDo: 
* Doku
* Business Canvas 
* Beschäftigung Notieren
* Präsentation

Dauer: 5 Stunden
