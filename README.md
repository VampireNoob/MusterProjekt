# Musterprojekt — Werkzeug zum Systemabgleich

**Case Study** zu einer Desktop-Anwendung, die im Rahmen meiner IHK-Ausbildung zum Fachinformatiker für Anwendungsentwicklung entstanden ist. Der Quellcode wird hier nicht veröffentlicht, da die ursprüngliche Codebasis vertrauliche Inhalte des Ausbildungsbetriebs enthält. Dieses Dokument beschreibt Problemstellung, Architektur und Vorgehen auf konzeptioneller Ebene, ohne firmenspezifische Details.

## 1. Problemstellung

Der Ausbildungsbetrieb nutzte zwei voneinander getrennte Kernsysteme für unterschiedliche Aufgabenbereiche. Zwischen beiden existierte keine automatisierte Schnittstelle. Der Abgleich der Daten war ein vollständig manueller, mehrstufiger Prozess: Daten aus System A abfragen, in System B manuell suchen, zeilenweise vergleichen, Abweichungen markieren, Korrekturen von Hand nachtragen. Das führte zu:

- Hohem Zeitaufwand pro Abgleichszyklus
- Starker Personenabhängigkeit (Wissen über den Prozess lag bei Einzelpersonen)
- Hoher Fehleranfälligkeit durch manuellen, zeilenweisen Vergleich
- Fehlender Transparenz über den aktuellen Abgleichsstatus

## 2. Lösung

Die Anwendung ist eine WPF-Desktopanwendung (MVVM-Architektur), die den Abgleich zwischen den beiden Systemen für mehrere priorisierte Kategorien automatisiert. Jede Kategorie wird als eigene Warteschlange verwaltet, wobei dringendere Aufgaben laufende, weniger dringende unterbrechen können.

Die Anwendung lädt automatisch Daten aus beiden Systemen, zeigt Abweichungen direkt in der Oberfläche an und ermöglicht Korrekturen aus der Anwendung heraus — statt zwischen mehreren Tools manuell hin- und herzuwechseln.

**Architektur (MVVM):**

- **Views** — WPF-Fenster (XAML)
- **ViewModels** — Datenaufbereitung/Darstellungslogik
- **Data** — Datenzugriff & Warteschlangen-Verwaltung
- **Models** — reine Datenklassen, ohne Abhängigkeiten (Fundament)

Die Umsetzung erfolgte schichtweise von unten nach oben: Models → Datenzugriffsschicht → ViewModels → Views.

**Vorgehensmodell:** Da die Anforderungen bereits zu Projektbeginn feststanden, fiel die Wahl auf das erweiterte Wasserfallmodell statt Scrum (für dieses Projekt nicht sinnvoll, da keine iterative Anforderungsklärung nötig war) oder das klassische Wasserfallmodell (zu unflexibel). Es bietet eine klare Phasenstruktur mit der Möglichkeit, bei Bedarf kontrolliert in vorherige Phasen zurückzuspringen.

## 3. Technische Entscheidungen

- **WPF + MVVM** — gewählt für eine saubere Trennung von UI und Logik sowie Testbarkeit der ViewModel-Schicht unabhängig von der Oberfläche.
- **C# / .NET** — starke Typisierung, LINQ für Datentransformationen, strukturierte Ausnahmebehandlung an den Schnittstellen.
- **PostgreSQL-Anbindung** — direkter, idiomatischer .NET-Datenbankzugriff.
- **Priorisierte Warteschlangen mit Verdrängungsmechanismus** — dringendere Aufgaben können laufende, weniger dringende Aufgaben unterbrechen, statt strikt der Reihe nach abzuarbeiten.
- **Tests: automatisiert + manuell** — automatisierte Unit-Tests deckten die ViewModel-/Warteschlangen-Logik ab; ergänzend manuelle Integrationstests gegen reale (nicht-produktive) Daten, da sich manches Verhalten erst im Zusammenspiel mit den echten Systemen zeigt.

## 4. Architekturdiagramm

![Musterprojekt Architektur](architecture-diagram.svg)

## 5. Ergebnisse

Das Projekt führte zu einer spürbaren Effizienzsteigerung im betrieblichen Ablauf: deutlich reduzierter Zeitaufwand pro Abgleichszyklus, geringere Fehleranfälligkeit durch automatisierten Vergleich, und höhere Transparenz über den Abgleichsstatus. Alle im Rahmen der Ausbildung gesetzten Ziele (funktional, qualitativ, zeitlich) wurden erreicht.

## 6. Ausblick

Geplante Erweiterungen für zukünftige Iterationen:

- Automatisches Laden der Daten in konfigurierbaren Zeitabständen, statt nur bei manuellem Aufruf
- Erweiterung der Prioritätslogik um zusätzliche Kategorien
- Langfristig: Vollautomatisierung des Abgleichs als Hintergrunddienst

## Kontakt

Meldet euch gerne über GitHub oder Instagram:
- GitHub: [@VampireNoob](https://github.com/VampireNoob)
- Instagram: [@vampirenoob](https://www.instagram.com/vampirenoob/)