Test Plan
1. Projekt
FHIR Patient API Testing

2. Testziel
Ziel dieses Projekts ist die Validierung der FHIR-R4-Patientenschnittstelle gegen die definierten Anforderungen des Sprint-Backlogs.

Es wird geprüft, ob:

-Patienten korrekt erstellt werden können
-Patienten gelesen und gesucht werden können
-Änderungen korrekt gespeichert werden
-Löschvorgänge erwartungsgemäß funktionieren
-Observations (Blutdruckwerte) Patienten zugeordnet werden können
-Fehlerfälle gemäß FHIR-Standard behandelt werden
-alle Tests automatisiert mit Newman ausführbar sind

3. Testumfang

Ressourcen:

-Patient
-Observation

HTTP-Methoden

-POST
-GET
-PUT
-PATCH
-DELETE


Tickets im Scope

QA-1 Patient anlegen
QA-2 Patient suchen und lesen
QA-3 Patientendaten ändern
QA-4 Patient löschen
QA-5 Messwert zuordnen
QA-6 Fehlerverhalten
QA-7 Regressionslauf


4. Außerhalb des Testumfangs
Folgende Bereiche werden nicht getestet:

-Performance Tests
-Lasttests
-Penetration Tests
-Browser-Tests
-UI-Tests
-Mobile Tests


5. Testumgebung
System under Test:

https://hapi.fhir.org/baseR4

Werkzeuge:

-Postman
-Newman
-GitHub
-GitHub Projects



6. Testdaten
Es werden ausschließlich fiktive Testdaten verwendet.

Beispiel:

Vorname: Max Nachname: Mustermann Geburtsdatum: 1990-01-01 Geschlecht: male

Es dürfen keine echten personenbezogenen Daten verwendet werden.


7. Risiken

-Öffentlicher HAPI-FHIR-Server kann zeitweise nicht erreichbar sein
-Testdaten können von fremden Benutzern verändert werden
-Serververhalten kann sich zwischen Testläufen ändern
-Nicht alle FHIR-Operationen werden vom Testserver vollständig unterstützt


8. Abbruchkriterien

Der Testlauf wird abgebrochen wenn:

-der HAPI-Server nicht erreichbar ist
-kritische Funktionen dauerhaft fehlschlagen
-keine gültigen Testdaten erstellt werden können

9. Abnahmekriterien

Das Projekt gilt als erfolgreich wenn:

-alle Happy-Path-Testfälle erfolgreich sind
-Fehlerfälle korrekt behandelt werden
-Newman ohne Fehler ausgeführt werden kann
-ein Testreport erzeugt wird