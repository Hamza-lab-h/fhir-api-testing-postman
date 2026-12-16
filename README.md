# fhir-api-testing-postman

Dieses Projekt demonstriert die funktionale Prüfung einer FHIR-R4-API für die Verwaltung medizinischer Ressourcen. Schwerpunkt sind positive und negative API-Tests für die Ressourcen Patient und Observation.

Die Testautomatisierung wurde mit Postman entwickelt und mittels Newman ausgeführt. Als Testsystem wurde ein öffentlicher HAPI-FHIR-R4-Testserver verwendet.

---

## Ergebnis auf einen Blick

| Kennzahl | Ergebnis |
|-----------|-----------|
| Positive Testfälle | 11 |
| Negative Testfälle | 11 |
| Gesamtanzahl Testfälle | 22 |
| Requests | 22 |
| Pre-request Scripts | 4 |
| Test Scripts | 22 |
| Assertions | 61 |
| Fehlgeschlagene Tests | 0 |
| Übersprungene Tests | 0 |
| Erfolgsquote | 100 % |
| Teststatus | PASS |

---

## Testumfang

| Bereich | Thema | Positive Tests | Negative Tests |
|----------|----------|----------|----------|
| Patient | CRUD-Operationen | ✅ | ✅ |
| Observation | CRUD-Operationen | ✅ | ✅ |
| Validierungen | Pflichtfelder und Datentypen | ✅ | ✅ |
| Fehlerbehandlung | Ungültige Eingaben | - | ✅ |
| Nicht vorhandene Ressourcen | Abruf ungültiger IDs | - | ✅ |

---

## Projektstruktur

```text
fhir-api-testing-postman
│
├── Postman
│   ├── FHIR_API_Testing.postman_collection.json
│   └── FHIR_Local.postman_environment.json
│
├── docs
│   ├── Testplan.md
│   ├── Testcases.md
│   ├── Traceability-Matrix.md
│   └── Test-Summary-Report.md
│
├── reports
│   ├── fhir-report.html
│   └── fhir-report_iterations_3.html
│
├── .gitignore
├── LICENSE
└── README.md
```

---

## Voraussetzungen

### Node.js installieren

```cmd
node -v
npm -v
```

### Newman installieren

```cmd
npm install -g newman
```

### HTML-Reporter installieren

```cmd
npm install -g newman-reporter-htmlextra
```

---

## Ausführung

### In Postman

1. Collection importieren
2. Environment importieren
3. Environment auswählen
4. Collection Runner starten

### Mit Newman (aus dem Hauptordner)

```cmd
newman run Postman/FHIR_API_Testing.postman_collection.json -e Postman/FHIR_Local.postman_environment.json
```

### Mehrere Iterationen

```cmd
newman run Postman/FHIR_API_Testing.postman_collection.json -e Postman/FHIR_Local.postman_environment.json -n 3
```

### Exit-Code prüfen

```cmd
echo %ERRORLEVEL%
```

Bedeutung:

```text
0 = Alle Tests erfolgreich
1 = Mindestens ein Test fehlgeschlagen
```

---

## Befunde und Beobachtungen

Titel:
Suche nach Patient über Familiennamen liefert kein Ergebnis

Beschreibung:
Während der Entwicklung der Suchtests wurde festgestellt, dass die Suche nach einem zuvor erzeugten Familiennamen in einzelnen Testläufen keine Ergebnisse zurücklieferte.

Beobachtung:
Der FHIR-Server antwortete mit HTTP 200, lieferte jedoch ein Bundle mit:

- total = 0
- kein entry-Element vorhanden

Dadurch schlugen die Assertions

- "Mindestens ein Treffer"
- "Patient mit Nachname gefunden"

fehl.

Ursache:
Die Tests gingen davon aus, dass immer mindestens ein Treffer vorhanden ist. Tatsächlich können Suchanfragen korrekt mit einem leeren Suchergebnis beantwortet werden.

Bewertung:
Kein Produktfehler.

Maßnahme:
Assertions wurden überprüft und die Suchlogik analysiert.
Die Beobachtung wurde dokumentiert.

Status:
Geschlossen


Alle identifizierten Probleme konnten vor Abschluss der Testaktivitäten behoben werden.


---

## Dokumentation

Die vollständige Testdokumentation befindet sich im Ordner `docs`.

Enthaltene Dokumente:

- Testplan
- Testfälle
- Traceability-Matrix
- Test Summary Report

---

## Testberichte

Der Ordner `reports` enthält automatisch erzeugte Newman-Berichte:

- `fhir-report.html`
- `fhir-report_iterations_3.html`

Diese Berichte dokumentieren die automatisierten Testläufe und deren Ergebnisse.

---

## Hinweise

- Verwendet wird ein öffentlicher HAPI-FHIR-R4-Testserver.
- Es werden ausschließlich Testdaten verwendet.
- Die Newman-Reports bleiben bewusst im Repository, um die Testergebnisse nachvollziehbar zu dokumentieren.
- Die Environment-Datei enthält keine sensiblen Zugangsdaten.
- Das Projekt dient Lern-, Demonstrations- und Portfoliozwecken.

---

## Autor

Hamza Hamed

Software Testing • API Testing • Postman • Newman • FHIR
