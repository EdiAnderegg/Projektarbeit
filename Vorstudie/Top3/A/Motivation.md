# Projektmotivation – Digitaler Gerätepass mit NFC

Ein mittelgrosses IT-Supportunternehmen betreut die
IT-Infrastruktur mehrerer Geschäftskunden. Dazu gehören
Arbeitsstationen, Notebooks, Monitore, Drucker und weitere
technische Geräte. Die Geräte werden regelmässig gewartet,
ersetzt oder bei Defekten durch den IT-Support untersucht.

Die relevanten Geräteinformationen sind teilweise in
unterschiedlichen Systemen abgelegt. Seriennummern befinden
sich auf Geräteetiketten, Kaufbelege in Dokumentenablagen,
Garantieinformationen auf Herstellerportalen und frühere
Reparaturen in bestehenden Supporttickets.

Meldet ein Kunde beispielsweise ein defektes Notebook,
muss der IT-Support zunächst verschiedene Informationen
zusammentragen. Oft benötigt er zusätzliche Angaben des
Kunden, bevor er den Fehler einordnen oder einen möglichen
Garantieanspruch überprüfen kann.

Im Rahmen einer Digitalisierung seiner Supportprozesse
möchte das Unternehmen untersuchen, ob sich diese
Informationsbeschaffung durch einen digitalen Gerätepass
vereinfachen lässt.

Dazu sollen die betreuten Geräte mit einem NFC-Tag
ausgestattet werden. Über diesen Tag gelangt der Benutzer
direkt zur zugehörigen Geräteseite einer geschützten
Web-Anwendung. Dort sollen berechtigte Personen die
relevanten Geräteinformationen abrufen, Reparaturen
nachvollziehen und Supportanfragen vorbereiten können.

Ziel ist es, wiederkehrende administrative Arbeiten zu
reduzieren, Informationen schneller bereitzustellen und
Supportmeldungen vollständiger zu erfassen.

Die Lösung könnte beispielsweise folgende Abläufe
unterstützen:

- **Gerätedefekt:** Ein Mitarbeiter stellt fest, dass sein
  Notebook nicht mehr startet. Er scannt den NFC-Tag,
  meldet sich an und beschreibt das Problem. Die Anwendung
  ergänzt vorhandene Gerätedaten und erstellt einen
  vorbereiteten Supporttext.

- **Garantieprüfung:** Ein Supportmitarbeiter möchte
  überprüfen, ob für einen defekten Monitor noch eine
  Garantie besteht. Über den Gerätepass ruft er die
  hinterlegten Kauf- und Garantieinformationen auf,
  sofern diese bereits erfasst wurden.

- **Reparaturhistorie:** Ein Gerät fällt wiederholt aus.
  Der Supporter kann bisherige Reparaturen und gemeldete
  Defekte einsehen, um die weitere Bearbeitung vorzubereiten.

- **Systemausfall:** Die Datenbank der Anwendung ist
  vorübergehend nicht erreichbar. Ein Monitoring-System
  erkennt den Ausfall und meldet ihn. Die Anwendung soll
  kontrolliert reagieren, anstatt fehlerhafte Daten
  auszugeben oder unkontrollierte Schreibvorgänge
  durchzuführen.

Die Herausforderung besteht insbesondere darin, die
bestehende Systemlandschaft sinnvoll einzubinden.

Ein zusätzlicher Gerätepass darf nicht dazu führen,
dass dieselben Daten in mehreren Systemen unabhängig
voneinander gepflegt werden müssen.

Im Rahmen der Vorstudie soll deshalb untersucht werden,
welchen tatsächlichen Mehrwert die Lösung gegenüber
bestehenden IT-Service-Management-Systemen bietet und
wie Softwareentwicklung und Systemtechnik gemeinsam
einen realisierbaren Prototyp erstellen können.
