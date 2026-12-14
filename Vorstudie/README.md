# Phase 1 – Vorstudie

## Ziel

Sammlung, Bewertung und Auswahl einer geeigneten
Projektidee für das interdisziplinäre Teamprojekt.
Eine Vorstudie ist nicht einfach nur eine Ideesammlung. Sie ist ein strukturiertes Entscheidungsprozess, der begründet, ob und wie ein Projekt weiterverfolgt werden soll.

Ziel ist es, eine Idee/Vision in den Vorstudienprozess einzubringen und mithilfe klarer Ziele, Projektabgrenzungen, Risiken, Lösungsvarianten zu erkennen, ob sie realisierbar ist und somit reif für ein Projekt ist.

## Gesammtmodell

```mermaid
flowchart TB
    IDEEN["6+ Projektideen<br/>Individuell formuliert<br/>Einheitliches Template"]

    VOTING["Gemeinsame Vorstellung und Voting<br/>Alle sechs Mitglieder entscheiden mit"]

    A["A – Favorit"]
    B["B – Reserve 1"]
    C["C – Reserve 2"]

    CHECK["Kurze Machbarkeitsprüfung<br/>aller drei Ideen"]

    ROLLEN["Funktionen · Rollen · Zusammenarbeit<br/> bestimmen"]

    STUDIE["Vertiefte Vorstudie für Projekt A<br/>Anforderungen auf hoher Ebene<br/>Ziele · Varianten · Risiken<br/>Wirtschaftlichkeit · Empfehlung"]

    EXPERTEN["11.01.2027 – Expertenentscheid<br/>5-Minuten-Pitch<br/>Genehmigung oder Überarbeitung"]

    IDEEN --> VOTING

    VOTING --> A
    VOTING --> B
    VOTING --> C

    A --> CHECK
    B --> CHECK
    C --> CHECK

    CHECK --> ROLLEN
    ROLLEN --> STUDIE
    STUDIE --> EXPERTEN

    classDef standard fill:#1c1c1c,stroke:#777,color:#fff
    classDef selected fill:#003d30,stroke:#00c878,color:#fff
    classDef reserve fill:#252525,stroke:#777,color:#fff

    class IDEEN,VOTING,CHECK,ROLLEN,EXPERTEN standard
    class A,STUDIE selected
    class B,C reserve
```

## Vorgehensweise

## Vorgehensweise und Projektstand

| Schritt | Vorgehen                                                    | Stand                   |
| ------- | ----------------------------------------------------------- | ----------------------- |
| 1       | [Projektideen sammeln](Projektmanagment/projekt_ideen.md)   | 8 Ideen eingereicht     |
| 2       | [Ideen vorstellen](Projektmanagment/idee_vorstellen.md)     | 30.11.2026 durchgeführt |
| 3       | [Voting](Projektmanagment/voting_idee.md)                   | 30.11.2026 durchgeführt |
| 4       | [Top 3 auswählen](Projektmanagment/top_idee.md)             | Auswahl dokumentiert    |
| 5       | [Hauptidee A vertiefen](Projektmanagment/vorstudie_idee.md) | In Bearbeitung          |
| 6       | [Elevator Pitch](Projektmanagment/elevator_pitch.md)        | Geplant                 |

## Bereits geleistete Arbeiten

### Ideensammlung

Acht Projektideen wurden anhand einer einheitlichen
Vorlage dokumentiert und im Repository eingereicht.

### Voting – 30.11.2026

Sechs Teilnehmende haben insgesamt 18 Stimmen vergeben.

| Idee                             | Stimmen |
| -------------------------------- | ------: |
| ExamSecure                       |       6 |
| Gerätepass mit NFC               |       4 |
| Modularer Schlafumgebungsmonitor |       4 |

### Auswahl der Hauptidee

Nach der anschliessenden fachlichen Bewertung
entschied sich das Team für:

- **A:** Gerätepass mit NFC
- **B:** Modularer Schlafumgebungsmonitor
- **C:** ExamSecure

Die Auswahl ist ein interner Teamentscheid.
Die rechnerische Bewertung ist im bestehenden
Protokoll noch nicht vollständig nachvollziehbar.

## Aktuelle Arbeiten

### Teamworkshop – 14.12.2026

Im Teams-Meeting diskutieren wir gemeinsam mögliche
Produktfunktionen, Projektrollen, Verantwortlichkeiten
und die Zusammenarbeit der beiden Fachrichtungen.

Dabei berücksichtigen wir die Interessen, Stärken und
Lernziele aller sechs Teammitglieder.

Die Ergebnisse bilden die Grundlage für die Aufteilung
der vertieften Vorstudie.

[Zu Rollen](Projektmanagment/Rollen.md)

## Projektorganisation

- [Templates](Templates/)
- [Ideensammlung](Ideen/)
- [Projektmanagement](Projektmanagement/)
- [Sitzungsprotokolle](Protokolle/)
- [Top 3 Projektideen](Top3/)

## Termine

[Zu => Termine](Termine.md)

## Relevante Dokumente

- [Alle Projektideen](Ideen/)
- [Top 3 und Motivationsgeschichten](Top3/README.md)
- [Voting-Protokoll](Protokolle/1_Voting.md)
- [Bewertungsprotokoll](Protokolle/2_Bewertungsmatrix_Top3.md)
- [Kurzprüfung](Protokolle/3_Kurzpruefung_TopIdee.md)
- [Rollen](Projektmanagment/Rollen.md)
- [Vorlagen](Templates/)
- [Termine](Termine.md)
