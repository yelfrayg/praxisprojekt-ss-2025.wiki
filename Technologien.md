## Übersetzungen

### DeepL API
Die **DeepL-API** wird verwendet, um Dokumente automatisch in verschiedene Sprachen zu übersetzen.  
Dadurch können Nutzerinnen und Nutzer Texte in ihrer Muttersprache lesen, was das Verständnis komplexer amtlicher Dokumente erheblich erleichtert.  
DeepL zeichnet sich durch eine besonders hohe Übersetzungsqualität und natürliche Ausdrucksweise aus.
Dazu können ebenfalls vereinzelte Wörter und Textpassagen übersetzt werden.

---

## Erklärungen und Handlungsanweisungen

### Ollama & Qwen
Für die automatische Generierung von Erklärungen und Handlungsanweisungen wird das lokale KI-Modell Qwen über Ollama eingesetzt.  
Die KI analysiert die eingehende Anfrage und liefert:
- einfache Zusammenfassungen über einen Textabschnitt,
- Erklärungen zu juristischen Begriffen.

Dies ermöglicht eine intuitive und unterstützende Nutzererfahrung ohne externe Abhängigkeiten von Cloud-KI-Anbietern.

---

## Dokumentendarstellung

### PDF24
Zur Anzeige und Verarbeitung der Dokumente wird PDF24 verwendet.  
Damit können PDF-Dateien im Browser angezeigt, extrahiert und zur weiteren KI-Verarbeitung vorbereitet werden.  
Ziel ist es, die Dokumente übersichtlich, interaktiv und zugänglich darzustellen.

---

## Dokumentenverwaltung und -speicherung

### Prisma + PostgreSQL
Für die Speicherung der Dokumente wird eine PostgreSQL-Datenbank verwendet.  
Die Kommunikation zwischen Backend und Datenbank erfolgt über das Prisma ORM, das eine strukturierte und sichere Datenmodellierung ermöglicht.

**Hauptfunktionen:**
- Upload und Verwaltung der Dokumente  
- Speicherung von Metadaten (z. B. Titel, Sprache, Datum)
- Speicherung des Inhalts in Bytes

Damit wird sichergestellt, dass alle Dateien zentral, sicher und leicht abrufbar sind.

---

## Leichte / Einfache Sprache

### Ollama
Neben den KI-Erklärungen wird **Ollama** auch zur Vereinfachung von Texten eingesetzt.  
Hierbei werden komplexe oder bürokratische Formulierungen in leichte Sprache übersetzt, um Menschen mit geringeren Sprachkenntnissen den Zugang zu offiziellen Informationen zu erleichtern.  
Das Ziel ist, Barrieren abzubauen und Informationen für alle verständlich zu machen.

---
