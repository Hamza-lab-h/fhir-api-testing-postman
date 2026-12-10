\# Test Cases



\## Projekt



FHIR API Testing mit Postman \& Newman



\## Testfallübersicht



| Ticket | Bereich | Testfälle |

|----------|----------|----------|

| QA-1 | Patient anlegen | TC-001 – TC-010 |

| QA-2 | Patient suchen/lesen | TC-011 – TC-024 |

| QA-3 | Patient ändern | TC-025 – TC-040 |

| QA-4 | Patient löschen | TC-041 – TC-050 |

| QA-5 | Observation | TC-051 – TC-065 |

| QA-6 | Fehlerverhalten | TC-066 – TC-080 |

| QA-7 | Regression/Newman | TC-081 – TC-095 |



\---



\# QA-1 Patient anlegen



| ID | Testfall | Technik | Priorität | Auto |

|----|-----------|----------|----------|------|

| TC-001 | Patient erfolgreich anlegen | Äquivalenzklasse gültig | P1 | Ja |

| TC-002 | Vorname fehlt | Äquivalenzklasse ungültig | P1 | Ja |

| TC-003 | Nachname fehlt | Äquivalenzklasse ungültig | P1 | Ja |

| TC-004 | Ungültiges Geschlecht | Äquivalenzklasse ungültig | P1 | Ja |

| TC-005 | Geburtsdatum in Zukunft | Grenzwertanalyse | P1 | Ja |

| TC-006 | Umlaute testen | Sonderzeichentest | P2 | Ja |

| TC-007 | Apostroph testen | Sonderzeichentest | P2 | Ja |

| TC-008 | Leerer Request Body | Fehlerklasse | P1 | Ja |

| TC-009 | Sehr langer Vorname | Grenzwertanalyse | P2 | Ja |

| TC-010 | Falscher Datentyp | Datentypentest | P1 | Ja |



\---



\# QA-2 Patient suchen und lesen



| ID | Testfall | Technik | Priorität | Auto |

|----|-----------|----------|----------|------|

| TC-011 | Patient über ID lesen | Äquivalenzklasse gültig | P1 | Ja |

| TC-012 | Nicht existierende ID lesen | Äquivalenzklasse ungültig | P1 | Ja |

| TC-013 | Nachname suchen | Äquivalenzklasse gültig | P1 | Ja |

| TC-014 | Unbekannter Nachname | Äquivalenzklasse ungültig | P1 | Ja |

| TC-015 | Suche mit Umlaut | Sonderzeichentest | P2 | Ja |

| TC-016 | Suche mit Apostroph | Sonderzeichentest | P2 | Ja |

| TC-017 | \_count=1 | Grenzwertanalyse | P2 | Ja |

| TC-018 | \_count=0 | Grenzwertanalyse | P2 | Ja |

| TC-019 | \_count=-1 | Grenzwertanalyse | P2 | Ja |

| TC-020 | Sehr großer \_count-Wert | Grenzwertanalyse | P3 | Ja |

| TC-021 | Suche über Geburtsdatum | Äquivalenzklasse gültig | P2 | Ja |

| TC-022 | Ungültiges Datumsformat | Äquivalenzklasse ungültig | P2 | Ja |

| TC-023 | Leerer Suchparameter | Fehlerklasse | P2 | Ja |

| TC-024 | Kombinierte Suche | Kombinationstest | P2 | Ja |



\---



\# QA-3 Patient ändern



| ID | Testfall | Technik | Priorität | Auto |

|----|-----------|----------|----------|------|

| TC-025 | PUT Änderung | Äquivalenzklasse gültig | P1 | Ja |

| TC-026 | Änderung verifizieren | Statusübergang | P1 | Ja |

| TC-027 | versionId erhöhen | Fachliche Regel | P1 | Ja |

| TC-028 | PATCH Vorname | Äquivalenzklasse gültig | P1 | Ja |

| TC-029 | PATCH Nachname | Äquivalenzklasse gültig | P2 | Ja |

| TC-030 | PATCH unbekannte ID | Äquivalenzklasse ungültig | P1 | Ja |

| TC-031 | PUT unbekannte ID | Äquivalenzklasse ungültig | P1 | Ja |

| TC-032 | Leerer PUT Body | Fehlerklasse | P2 | Ja |

| TC-033 | Ungültiges JSON | Fehlerklasse | P2 | Ja |

| TC-034 | Falscher Datentyp | Datentypentest | P2 | Ja |

| TC-035 | Pflichtfeld entfernen | Fehlerklasse | P2 | Ja |

| TC-036 | Ungültiges Geschlecht | Fehlerklasse | P2 | Ja |

| TC-037 | Umlaute nach Änderung | Sonderzeichentest | P3 | Ja |

| TC-038 | Apostroph nach Änderung | Sonderzeichentest | P3 | Ja |

| TC-039 | Sehr langer Name | Grenzwertanalyse | P3 | Ja |

| TC-040 | Mehrere Felder ändern | Kombinationstest | P3 | Ja |



\---



\# QA-4 Patient löschen



| ID | Testfall |

|----|-----------|

| TC-041 | Patient löschen |

| TC-042 | Gelöschten Patient lesen |

| TC-043 | DELETE unbekannte ID |

| TC-044 | DELETE zweimal |

| TC-045 | DELETE ohne ID |

| TC-046 | DELETE mit Sonderzeichen |

| TC-047 | Direkt nach Erstellung löschen |

| TC-048 | Suche nach gelöschtem Patient |

| TC-049 | Mehrere Patienten löschen |

| TC-050 | DELETE Responsezeit |



\---



\# QA-5 Observation



| ID | Testfall |

|----|-----------|

| TC-051 | Blutdruck speichern |

| TC-052 | Observation lesen |

| TC-053 | Patient Referenz prüfen |

| TC-054 | Observation ohne Patient |

| TC-055 | Ungültige Patient Referenz |

| TC-056 | Negativer Wert |

| TC-057 | Negativer diastolischer Wert |

| TC-058 | Extrem hoher Wert |

| TC-059 | Nur systolischer Wert |

| TC-060 | Nur diastolischer Wert |

| TC-061 | Fehlendes Statusfeld |

| TC-062 | Ungültiger Status |

| TC-063 | Mehrere Observations |

| TC-064 | Dezimalwerte |

| TC-065 | Lange Kommentare |



\---



\# QA-6 Fehlerverhalten



| ID | Testfall |

|----|-----------|

| TC-066 | Leerer Request Body |

| TC-067 | Ungültiges JSON |

| TC-068 | Pflichtfeld fehlt |

| TC-069 | Ungültiger Gender |

| TC-070 | Datentypfehler |

| TC-071 | Ungültiges Datumsformat |

| TC-072 | Sehr langer Vorname |

| TC-073 | Sehr langer Nachname |

| TC-074 | Sonderzeichen |

| TC-075 | Null-Werte |

| TC-076 | Leere Strings |

| TC-077 | Unbekannte Felder |

| TC-078 | Falscher Content-Type |

| TC-079 | Fehlender Content-Type |

| TC-080 | OperationOutcome prüfen |



\---



\# QA-7 Regression



| ID | Testfall |

|----|-----------|

| TC-081 | Gesamte Collection ausführen |

| TC-082 | Alle Requests laufen |

| TC-083 | Smoke Suite |

| TC-084 | HTML Report erzeugen |

| TC-085 | Regression Create |

| TC-086 | Regression Update |

| TC-087 | Regression Delete |

| TC-088 | Regression Observation |

| TC-089 | Alle Assertions erfolgreich |

| TC-090 | Fehlerreport prüfen |

| TC-091 | Exit Code bei Fehler |

| TC-092 | Negativtests prüfen |

| TC-093 | Responsezeiten messen |

| TC-094 | Mehrfachläufe |

| TC-095 | Testreport prüfen |



\---



\# Zusammenfassung



Gesamtanzahl Testfälle: 95



Schwerpunkte:



\- Funktionale Tests

\- Negativtests

\- Grenzwertanalyse

\- Sonderzeichentests

\- FHIR Validierung

\- Regression Testing

\- Newman Automation



Status: Freigegeben für Implementierung

