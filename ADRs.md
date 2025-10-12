# ADR1: Entscheidung für PostgreSQL mit Prisma

## Status
Akzeptiert

## Kontext
Ich benötige eine relationale Datenbank, um Dokumente zu speichern.
Die Daten sollen strukturiert, sicher und leicht abfragbar sein.

## Entscheidung
Wir verwenden PostgreSQL als Datenbank und Prisma ORM für den Datenzugriff.

## Begründung
- Open-Source und stabil
- Gute Integration mit Node.js
- Prisma bietet Typsicherheit und einfache Migrationen
- Skalierbar und für komplexe Datenmodelle geeignet

## Alternativen
- MongoDB (verworfen, da Dokumentenstruktur weniger geeignet)
- MySQL (ähnlich, aber geringere Integration mit Prisma)

## Konsequenzen
- Einrichtung einer PostgreSQL-Instanz erforderlich
- Schulung im Umgang mit Prisma-Migrationen notwendig


---


# ADR 002: Entscheidung für DeepL als Übersetzungsservice

## Status
Akzeptiert

## Kontext
Die Anwendung soll Nutzerinnen und Nutzern helfen, offizielle Dokumente in ihrer Muttersprache zu verstehen.  
Dazu wird ein Übersetzungsdienst benötigt, der qualitativ hochwertige und natürliche Übersetzungen liefert.  
Die Übersetzung muss automatisiert, sicher und für viele Sprachen verfügbar sein.

## Entscheidung
Ich verwende die DeepL API für alle automatischen Übersetzungen innerhalb der Anwendung.

## Begründung
- DeepL bietet sehr hohe Übersetzungsqualität, insbesondere bei komplexen Texten.  
- Unterstützt viele relevante Sprachen (z. B. Arabisch, Englisch, Französisch, Deutsch).  
- Leichte Integration über API.  
- Datenschutzkonform, da über API-Keys kontrollierbar und skalierbar.

## Alternativen
- Google Translate API  
  → Mehr Sprachen, aber geringere Qualität und Datenschutzbedenken.  
- LibreTranslate
  → Open Source, aber weniger Sprachen und geringere Qualität.  

## Konsequenzen
- Übersetzungskosten abhängig vom Textvolumen.  
- Netzwerkanfragen müssen asynchron und effizient gehandhabt werden.  


---


# ADR 003: Entscheidung für lokale KI mit Ollama und Qwen

## Status
Akzeptiert

## Kontext
Die Anwendung soll Dokumentinhalte nicht nur übersetzen, sondern auch erklären und Handlungsempfehlungen geben.  
Dazu wird eine KI benötigt, die lokal oder datenschutzfreundlich betrieben werden kann und Texte versteht.  
Externe Cloud-Modelle (z. B. OpenAI GPT-4) sind leistungsfähig, aber mit Datenschutzrisiken verbunden.

## Entscheidung
Ich verwende Ollama als lokale KI-Laufzeitumgebung und das Qwen-Modell für natürliche Sprachverarbeitung.

## Begründung
- Ollama ermöglicht die Ausführung von KI-Modellen lokal oder auf einem privaten Server.  
- Qwen (ein leistungsfähiges Open-Source-Sprachmodell) kann auf Deutsch, Englisch, Französisch, Arabisch, Türkisch und Persisch gute Antworten liefern.  
- Keine Abhängigkeit von externen Cloud-Diensten → Datenschutzfreundlich.  
- Unterstützt auch die Vereinfachung in leichter Sprache.  

## Alternativen
- OpenAI GPT-4 
  → Sehr leistungsfähig, aber kostenpflichtig und datenschutzkritisch.  
- Gemma / Mistral / LLaMA
  → Gute Alternativen, aber weniger fein abgestimmt für Mehrsprachigkeit und Textvereinfachung.  

## Konsequenzen
- Erfordert Installation von Ollama auf dem Server.  
- Erhöhter Rechenbedarf bei lokalen Inferenzprozessen.  
- Updates und Modelloptimierungen müssen manuell gepflegt werden.  
- Deutlich geringere Abhängigkeit von Cloud-Diensten.  

