\# Traceability Matrix



\## Projekt



FHIR API Testing mit Postman \& Newman



\---



\## Ziel



Sicherstellen, dass jede Anforderung durch Testfälle abgedeckt wird.



\---



\# Übersicht



| Requirement | Beschreibung | Testfälle | Automatisiert |

|-------------|-------------|------------|---------------|

| QA-1 | Patient erstellen | TC-001 – TC-010 | Ja |

| QA-2 | Patient suchen und lesen | TC-011 – TC-024 | Ja |

| QA-3 | Patient aktualisieren | TC-025 – TC-040 | Ja |

| QA-4 | Patient löschen | TC-041 – TC-050 | Ja |

| QA-5 | Observation erstellen | TC-051 – TC-065 | Ja |

| QA-6 | Fehlerbehandlung | TC-066 – TC-080 | Ja |

| QA-7 | Regression und Newman | TC-081 – TC-095 | Ja |



\---



\# QA-1 Patient erstellen



| Requirement | Beschreibung | Testfälle |

|-------------|-------------|------------|

| QA-1.1 | Patient kann erstellt werden | TC-001 |

| QA-1.2 | Pflichtfelder validieren | TC-002, TC-003 |

| QA-1.3 | Geschlecht validieren | TC-004 |

| QA-1.4 | Geburtsdatum validieren | TC-005 |

| QA-1.5 | Sonderzeichen unterstützen | TC-006, TC-007 |

| QA-1.6 | Leere Requests behandeln | TC-008 |

| QA-1.7 | Grenzwerte prüfen | TC-009 |

| QA-1.8 | Datentypen validieren | TC-010 |



\---



\# QA-2 Patient lesen



| Requirement | Beschreibung | Testfälle |

|-------------|-------------|------------|

| QA-2.1 | Patient mit ID lesen | TC-011 |

| QA-2.2 | 404 bei unbekannter ID | TC-012 |

| QA-2.3 | Nach Name suchen | TC-013 |

| QA-2.4 | Keine Treffer behandeln | TC-014 |

| QA-2.5 | Sonderzeichen suchen | TC-015, TC-016 |

| QA-2.6 | Pagination prüfen | TC-017 bis TC-020 |

| QA-2.7 | Nach Geburtsdatum suchen | TC-021 |

| QA-2.8 | Ungültige Suchparameter | TC-022, TC-023 |

| QA-2.9 | Kombinierte Suche | TC-024 |



\---



\# QA-3 Patient ändern



| Requirement | Beschreibung | Testfälle |

|-------------|-------------|------------|

| QA-3.1 | Vollständiges Update | TC-025 |

| QA-3.2 | Änderung prüfen | TC-026 |

| QA-3.3 | Versionierung | TC-027 |

| QA-3.4 | PATCH unterstützen | TC-028, TC-029 |

| QA-3.5 | Unbekannte ID behandeln | TC-030, TC-031 |

| QA-3.6 | Fehlerhafte Requests | TC-032 bis TC-036 |

| QA-3.7 | Sonderzeichen speichern | TC-037, TC-038 |

| QA-3.8 | Grenzwerte prüfen | TC-039 |

| QA-3.9 | Mehrfachänderungen | TC-040 |



\---



\# QA-4 Patient löschen



| Requirement | Beschreibung | Testfälle |

|-------------|-------------|------------|

| QA-4.1 | Patient löschen | TC-041 |

| QA-4.2 | Gelöschten Patient lesen | TC-042 |

| QA-4.3 | Unbekannte ID behandeln | TC-043 |

| QA-4.4 | DELETE mehrfach ausführen | TC-044 |

| QA-4.5 | Fehlerhafte DELETE Requests | TC-045, TC-046 |

| QA-4.6 | Workflow testen | TC-047 |

| QA-4.7 | Suche nach Löschen | TC-048 |

| QA-4.8 | Mehrfaches Löschen | TC-049 |

| QA-4.9 | Performance prüfen | TC-050 |



\---



\# QA-5 Observation



| Requirement | Beschreibung | Testfälle |

|-------------|-------------|------------|

| QA-5.1 | Observation speichern | TC-051 |

| QA-5.2 | Observation lesen | TC-052 |

| QA-5.3 | Patient Referenz prüfen | TC-053 |

| QA-5.4 | Referenz validieren | TC-054, TC-055 |

| QA-5.5 | Werte validieren | TC-056 bis TC-060 |

| QA-5.6 | Status validieren | TC-061, TC-062 |

| QA-5.7 | Mehrere Observations | TC-063 |

| QA-5.8 | Dezimalwerte unterstützen | TC-064 |

| QA-5.9 | Lange Kommentare | TC-065 |



\---



\# QA-6 Fehlerbehandlung



| Requirement | Beschreibung | Testfälle |

|-------------|-------------|------------|

| QA-6.1 | Leerer Body | TC-066 |

| QA-6.2 | JSON Fehler | TC-067 |

| QA-6.3 | Pflichtfelder prüfen | TC-068 |

| QA-6.4 | Enum Validation | TC-069 |

| QA-6.5 | Datentyp Validation | TC-070 |

| QA-6.6 | Datumsvalidierung | TC-071 |

| QA-6.7 | Grenzwerte | TC-072, TC-073 |

| QA-6.8 | Sonderzeichen validieren | TC-074 |

| QA-6.9 | Nullwerte validieren | TC-075 |

| QA-6.10 | Leere Strings validieren | TC-076 |

| QA-6.11 | Zusätzliche Felder behandeln | TC-077 |

| QA-6.12 | Header prüfen | TC-078, TC-079 |

| QA-6.13 | OperationOutcome prüfen | TC-080 |



\---



\# QA-7 Regression



| Requirement | Beschreibung | Testfälle |

|-------------|-------------|------------|

| QA-7.1 | Gesamte Collection ausführen | TC-081 |

| QA-7.2 | Alle Requests starten | TC-082 |

| QA-7.3 | Smoke Suite | TC-083 |

| QA-7.4 | HTML Report | TC-084 |

| QA-7.5 | CRUD Regression | TC-085 bis TC-088 |

| QA-7.6 | Assertions prüfen | TC-089 |

| QA-7.7 | Fehlerreport prüfen | TC-090 |

| QA-7.8 | Exit Code prüfen | TC-091 |

| QA-7.9 | Negativtests ausführen | TC-092 |

| QA-7.10 | Performance messen | TC-093 |

| QA-7.11 | Wiederholbarkeit prüfen | TC-094 |

| QA-7.12 | Report Inhalte prüfen | TC-095 |



\---



\# Coverage Summary



| Bereich | Anforderungen | Testfälle |

|----------|----------|----------|

| QA-1 | 8 | 10 |

| QA-2 | 9 | 14 |

| QA-3 | 9 | 16 |

| QA-4 | 9 | 10 |

| QA-5 | 9 | 15 |

| QA-6 | 13 | 15 |

| QA-7 | 12 | 15 |



\## Gesamtabdeckung



\- Anforderungen: 69

\- Testfälle: 95

\- Traceability: 100%

