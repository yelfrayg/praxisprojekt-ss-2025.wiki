## Mehrsprachigkeit mit DeepL API Einbindung

### Problem:

Die Dokumentenübersetzung soll per einfachem Mausclick des Nutzer gestartet werden, sodass der Nutzer Nutzer aus einer Auswahl von Sprachen wählen kann.
### Stakeholder:
* Nutzer

### Scope:

Das Testen der Dokumenten-/Textübertragung von Server an DeepL-API. Zudem die Auswahl einzelner Textabschnitte und das Hochladen von Dokumenten + Empfang (und sichere Speicherung der Ergebnisse auf der Server-Seite + evtl. Einbindung von Datenbank).

### Ressources:

* Ansprechbare API von DeepL

### Success Criteria:

* Der Client kann ein Dokument erfolgreich auswählen und dies dem Server mitteilen.
* Der Server empfängt Dokument und sendet dieses an API.
* Der Client erhält eine Bestätigung der erfolgreichen Übertragung.

***

## Leichte Sprache
### Problem:

Die Dokumentenübersetzung soll neben verschiedenen Sprachen auch Leichte Sprache unterstützen um Personen mit eingeschränkten Deutsch-Kenntnissen zu unterstützen/fördern.
### Stakeholder:
* Nutzer mit Grundkenntnissen der deutschen Sprache.
* Menschen mit Autismus
* Menschen mit Legasthenie
* Ältere Menschen
* Demenzkranke Menschen

### Scope:

Das Testen der Dokumenten-/Textübertragung vom Server an DeepL-API. Zudem die Auswahl einzelner Textabschnitte und das Hochladen von Dokumenten + Empfang (und sichere Speicherung der Ergebnisse auf der Server-Seite + evtl. Einbindung von Datenbank).

### Ressources:

* Ansprechbare API von SUMM API
* Nutzen von KI-Dienst der auf privatem Server läuft (s. ollama)

### Success Criteria:

* Erfolgreiche Übersetzung von Beamten-Deutsch in Leichte Sprache
* Vereinfachung des Textes/Inhalts

***

## Handlungsanweisungen

### Problem:

Auch nach einer korrekten Übersetzung kann es für Nutzer immer noch zu Verständnisproblemen kommen. Mithilfe eines (generierten) Leitfadens kann dem Nutzer das Arbeiten erleichtert werden.
### Stakeholder:
* Nutzer mit Verständnisproblemen

### Scope:

Das Extrahieren einer Erklärung von Daten aus einem Dokument (Wie steht noch aus!)

### Ressources:

* Ansprechen von server-seitigen KI-Dienst

### Success Criteria:

* Dem Client werden hierarchisch seine nächsten Schritte aufgezählt
* Der Client hat durch die Anweisung ein besseres Verständnis für den Dokumentenaufbau
***
***
## (Text-To-Speech)
### Problem:

Nutzer sollen per Mausklick die Möglichkeit haben, ein Dokument oder ausgewählte Textabschnitte in eine gewünschte Sprache zu übersetzen und sich das Ergebnis vorlesen zu lassen. Dabei sollen sie aus einer Liste unterstützter Sprachen wählen können.
### Stakeholder:
* Nutzer mit Sehschwäche
* Nutzer mit Legasthenie
* Nutzer, die eine Sprache lernen, aber immer noch Probleme in dieser Sprache haben
* Pendler

### Scope:

Das Testen der Dokumenten-/Textübertragung von Server an DeepL-API. Zudem die Auswahl einzelner Textabschnitte und das Hochladen von Dokumenten + Empfang (und sichere Speicherung der Ergebnisse auf der Server-Seite + evtl. Einbindung von Datenbank).

### Ressources:

* Deepl API für Übersetzungen
* Talkify, text-to-speech.js (es gibt vieeele JS Libraries)

### Success Criteria:

* Die übersetzte Version wird dem Nutzer auf Anfrage vorgelesen
* Ausgewählte Passagen können markiert, übersetzt und gespeichert werden