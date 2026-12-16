# \# fhir-api-testing-postman



\## Projektübersicht



Dieses Projekt demonstriert automatisierte API-Tests für einen FHIR-Server (Fast Healthcare Interoperability Resources) mit Postman und Newman.



Ziel des Projekts ist es, sowohl positive als auch negative Testfälle zu erstellen und die API-Antworten hinsichtlich Statuscodes, Datenstruktur und Fehlerbehandlung zu validieren.



\## Verwendete Technologien



\- Postman

\- Newman

\- FHIR R4

\- REST API Testing

\- JavaScript

\- Git

\- GitHub



\## Abgedeckte Testfälle



\### Positive Tests



\- Patient erstellen

\- Patient abrufen

\- Patient Data ändern

\- Patient Data abrufen

\- Data teilweise ändern

\- Observation erstellen

\- Observation abrufen

\- Ressourcen aktualisieren

\- Ressourcen löschen

\- Ressourcen abrufen/ lesen



\### Negative Tests


\- Ungültiger Gender-Wert

\- Nicht vorhandene Ressource

\- Ungültige Request-Daten

\- Fehlende Pflichtfelder

\- Falscher Daten-Type 

\- Leerer Request Body

\- Falsches Datumsformat

\- Ungültige HTTP-Methode







\## Projektstruktur



```text

fhir-api-testing-postman

│

├── Postman

│   ├── FHIR\_API\_Testing.postman\_collection.json

│   └── FHIR\_Local.postman\_environment.json

│

├── docs

│   ├── Testplan

│   ├── Testcases

│   ├── Traceability-Matrix

│   └── Test-Summary-Report

│

├── reports

│   ├── fhir-report.html

│   └── fhir-report\_iterations\_3.html

│

├── LICENSE

│

└── README.md

\## Ausführung in Postman



1\. Collection importieren

2\. Environment importieren

3\. Environment auswählen

4\. Collection Runner starten







\## Ausführung mit Newman



\### Installation



```cmd

npm install -g newman

```



\### Testlauf starten



```cmd

newman run FHIR\_API\_Testing.postman\_collection.json -e FHIR\_Local.postman\_environment.json

```



\### Mehrere Iterationen ausführen



```cmd

newman run FHIR\_API\_Testing.postman\_collection.json -e FHIR\_Local.postman\_environment.json -n 2

```



\---



\## Testergebnis prüfen



Exit-Code ausgeben:



```cmd

echo %ERRORLEVEL%

```



Ergebnis:



```text

0

```



Bedeutung:



\- Alle Tests erfolgreich

\- Keine fehlgeschlagenen Assertions

\- Collection vollständig ausgeführt



\## Lernziele



Mit diesem Projekt wurden folgende Themen praktisch umgesetzt:



\- API-Testing

\- FHIR-Ressourcen

\- Positive und Negative Tests

\- Testautomatisierung mit Newman

\- Ausführung über die Kommandozeile

\- Validierung von HTTP-Statuscodes

\- Vorbereitung auf CI/CD-Pipelines





\## Beispiel erfolgreicher Testlauf



\- Requests erfolgreich ausgeführt

\- Assertions erfolgreich validiert

\- Exit Code = 0



\## Autor



Hamza Hamed







