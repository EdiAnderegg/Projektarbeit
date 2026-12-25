# Sitzungsprotokoll – Gerätepass mit BLE-Gateways und Inventarkennzeichnung

## Sitzungsinformationen

| Feld | Inhalt |
| --- | --- |
| Datum | 21.12.26 |
| Beginn / Ende | 19:00-20:00 |
| Ort / Medium | Teams Online |
| Sitzungsleitung | Drilon |
| Protokollführung | Almir |
| Teilnehmende | 4 |
| Abwesende | Sangieth, Edi |

## 1. Ziel der Sitzung

Das Team wollte klären, wie sich die automatische Standorterfassung und die Inventarisierung am Gerät verbinden lassen. Dazu besprach es den Aufbau mit Gateways und Beacons sowie die Auswahl geeigneter NFC-Tags.

## 2. Traktanden

| Nr. | Thema |
| --- | --- |
| 1 | Automatische Standorterfassung mit Gateways und Beacons |
| 2 | Auswahl der Beacons und NFC-Tags für verschiedene Geräte |
| 3 | Inventarisierung per NFC oder QR-Code direkt am Beacon |

## 3. Besprochene Themen

### Thema 1 – Zusammenspiel von Gateways und Beacons

**Diskussion:**

Jedes zu erfassende Gerät erhält einen Beacon, der seine Kennung per Bluetooth Low Energy (BLE) sendet. Fest installierte Empfangsstationen (Gateways) leiten die Kennung und die gemessene Signalstärke an einen zentralen Dienst weiter. Dieser vergleicht die Messungen und ordnet das Gerät nach Möglichkeit einer Zone zu.

**Ergebnis:**

Die Standorterfassung soll automatisch erfolgen. Als möglicher Testaufbau sind zwei Räume mit je einem vorhandenen Raspberry Pi 5 als Gateway vorgesehen. Die Platzierung der Gateways und die Zuverlässigkeit der Raumzuordnung sind noch zu prüfen. Räume könnten je nach funktionaler Machbarkeit durch Esp32 erweitert werden.

![alt text](image.png)

### Thema 2 – Auswahl der Beacons und NFC-Tags

**Diskussion:**

Für Laptops ist eine flache Bauform wichtig. Bei Druckern und Desktop-PCs steht mehr Platz für die Befestigung zur Verfügung. Aus der bisherigen Vorstudie kommen das Lansitec B002 für Laptops und der Teltonika EYE Beacon für grössere Geräte infrage. Bei der NFC-Auswahl ist entscheidend, ob ein Smartphone über den Tag den Gerätepass öffnen kann.

**Ergebnis:**

Die genannten Modelle bleiben Kandidaten. Die genaue Wahl des NFC-Tags und der Beacon-Modelle ist offen. Für jedes Modell ist zu klären, ob sich ein Link zum Gerätepass direkt per NFC auslesen lässt oder ein zusätzlicher NFC-Aufkleber auf dem Beacon nötig wäre. Ebenfalls kritisch ist die Laufzeit der Batterie im echten Gebrauch.

https://www.digitec.ch/de/s1/product/teltonika-eye-beacon-netzwerk-zubehoer-zubehoer-netzwerk-31807075?utm_source=chatgpt.com&openBlocks=description-specifications

https://market.thingpark.com/bluetooth-label-100-0b002.html


### Thema 3 – Inventarisierung direkt am Beacon

**Diskussion:**

Bei der Inventur soll eine Fachperson das Smartphone an den Beacon halten oder einen darauf angebrachten QR-Code scannen können. Die Anwendung soll daraufhin denselben Gerätepass öffnen, dem auch die BLE-Kennung zugeordnet ist. So kann die Fachperson vor Ort prüfen, ob das erfasste Gerät zum angezeigten Inventareintrag gehört.

**Ergebnis:**

Der Beacon soll zugleich als Inventarkennzeichnung dienen. Ob das Team dafür NFC oder einen QR-Code einsetzt, bleibt offen.

## 4. Entscheidungen

| Nr. | Entscheidung | Begründung |
| --- | --- | --- |
| E-01 | Für die automatische Standorterfassung setzt das Team auf BLE-Beacons an den Geräten und fest installierte Gateways. | Ein Raumwechsel soll auch ohne manuellen Scan erfasst werden. |
| E-02 | Die Inventarkennzeichnung wird direkt am Beacon angebracht oder darin integriert. Dafür kommen NFC oder QR-Code infrage. | Die Standorterfassung und der Scan vor Ort sollen zum selben Inventareintrag führen. |

## 5. Aufgaben und Massnahmen

Die folgenden Aufgaben und Zuständigkeiten sind Vorschläge. Persönliche Zuteilungen, Termine und GitHub-Issues sind noch offen.

| Aufgabe | Verantwortlich | Termin | GitHub-Issue |
| --- | --- | --- | --- |
| Für beide Beacon-Modelle NFC-Funktion, Platz für einen QR-Code, Musterpreise und Lieferbarkeit prüfen. | Systemtechnik | Offen | Offen |
| Zwei Gateways einrichten und Raumwechsel mit einem Testgerät protokollieren. | Systemtechnik | Offen | Offen |
| BLE-Kennung und Scan-Link einem gemeinsamen Inventareintrag zuordnen. | Applikationsentwicklung | Offen | Offen |
| NFC und QR-Code am Laptop und am Drucker testen. Prüfen, ob jeder Scan den richtigen Gerätepass öffnet. | Beide Fachrichtungen | Offen | Offen |

## 6. Risiken und offene Fragen

| Thema | Beschreibung | Nächster Schritt |
| --- | --- | --- |
| NFC-Funktion | Eine NFC-Funktion zur Konfiguration des Beacons allein genügt für den Gerätepass nicht. | Mit einem Smartphone prüfen, ob sich ein eigener Link speichern und öffnen lässt. |
| Lesbarkeit | Auf kleinen Beacons ist die Fläche für einen QR-Code begrenzt. Metall am Gerät kann den NFC-Scan beeinträchtigen. | Beide Varianten am vorgesehenen Montageort testen. |
| Raumzuordnung | Mehrere Gateways können denselben Beacon empfangen. | Messungen in beiden Räumen und im Türbereich vergleichen. Bei unklarer Zuordnung keine neue Zone bestätigen. |
| Beacon-Wechsel | Wie bleibt der Gerätepass beim Austausch eines Beacons erhalten? | Den Austausch an einem Testgerät durchspielen und die alte Zuordnung aufheben. |
| Budget | Die Gesamtkosten für Beacons, Kennzeichnung und Versand sind offen. | Angebote einholen und mit dem Zusatzbudget von CHF 500 abgleichen. |

## 7. Nächste Sitzung

**Datum:** Offen

**Vorgesehene Themen:** Präsentation Elevator Pitch Seitens Softwareentwicklung kontrollieren, Kurze Besprechung vor dem Pitch.

## 8. Protokollstatus

- [x] Entwurf
- [ ] Vom Team überprüft
- [ ] Freigegeben
