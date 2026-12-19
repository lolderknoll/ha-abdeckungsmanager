# Abdeckungsmanager für Home Assistant

**V3.0.5** · Ein Blueprint pro Raffstore oder Rollo. Die Automation kombiniert Tageslicht, Sichtschutz, Beschattung, Fensterkontakte und manuelle Bedienung. Bei Raffstores kann sie Höhe und Lamellen getrennt einstellen.

## Schnellstart

1. [Blueprint herunterladen](abdeckungsmanager_v3_0_5.yaml) und als `/config/blueprints/automation/abdeckungsmanager_v3_0_5.yaml` speichern. Der Blueprint nennt Home Assistant 2024.10.0 als Mindestversion.
2. Automationen neu laden und eine Automation aus dem Blueprint erstellen. Zunächst nur eine Abdeckung einrichten. Eine bisherige Steuerung für dieselbe Abdeckung vor dem Wechsel deaktivieren.
3. Die zehn Pflichtfelder gemäß Tabelle zuordnen. Für den Tagesbetrieb zusätzlich eine Tagesfreigabe auswählen. **Eine leere Liste gilt als dunkel.** Im Normalbetrieb führt das standardmäßig zum Schließen.
4. Vor dem Aktivieren die Fahrgrenzen, Wind- und Brandziele und die Rückmeldung des Antriebs prüfen. Der Blueprint sendet Fahrbefehle direkt.

| Pflichtfeld | Erwarteter Wert |
| --- | --- |
| Abdeckung | Eine Abdeckung mit Positionsrückmeldung. 0 % ist geschlossen, 100 % offen. |
| Hauszustand | Auswahlliste mit `Normal`, `Morgen`, `Ruhe/Abend` und `Schlaf` |
| Betriebsart | Eigene Auswahlliste mit `Automatik` und `Manuell` |
| Raumvorgabe | Auswahlliste mit `Automatik` und gewünschten Zielen wie `Sichtschutz` oder `Geschlossen` |
| Brandalarm | Signal, das bei Brand auf `on` wechselt |
| Windalarm | Signal, das bei Windalarm auf `on` wechselt |
| Ausführungssperre | Eigener Ein/Aus-Helfer je Abdeckung |
| Beschattung | Signal für aktuellen Beschattungsbedarf |
| Sichtschutz | Signal für aktuellen Sichtschutzbedarf |
| Diagnose | Eigener Texthelfer mit 255 Zeichen je Abdeckung |

## Welche Regel gewinnt?

Höhere Zahlen haben Vorrang. Die Signale für Helligkeit und Bedarf werden außerhalb des Blueprints gebildet.

| Priorität | Regel |
| --- | --- |
| 100 / 90 | Brand / Wind |
| 80 / 70 | Kontakt / manuelle Betriebsart |
| 60 / 56 | Schlaf / erzwungene Abendschließung |
| 55 / 50 | Raumvorgabe am Abend / Abendstellung |
| 45 / 40 | Morgen / Normal bei Dunkelheit |
| 30 / 20 / 15 / 10 | Raumvorgabe bei Tageslicht / Sichtschutz / Beschattung / heller Normalbetrieb |

## Konfigurationsbeispiele

- **Kinderzimmer** – Morgenstellung „Geschlossen“ wählen. In Automatik bleibt die Abdeckung auch bei Tagesfreigabe geschlossen, wenn der Modus noch auf Morgen ist und sofern keine höherrangige Regel greift.
- **Abends schließen** – „Bei Ruhe/Abend schließen“ aktivieren und die Raumvorgabe bei Schlafbeginn zurücksetzen. Ohne Abendschließung hält die Abendregel bei Dunkelheit die aktuelle Stellung. Weil z.B. Kinder wieder gweckt werden wenn im Nachbarraum sich die Abdeckungen bewegen.

### Von der Beschattung zum abendlichen Sichtschutz

Am späten Nachmittag verschwindet die Sonne hinter dem Nachbarhaus. Die Beschattung endet, aber es ist noch hell. Normalerweise würde der Raffstore jetzt ganz hochfahren und kurz darauf für den abendlichen Sichtschutz wieder herunterfahren. Die Übergangsregel vermeidet diesen Umweg.

Wähle **„Position und Lamellen beibehalten“** und aktiviere die Lichtregel. Damit der Raffstore in der Beschattungsstellung bleibt, muss das Signal **„Bald Sichtschutz“ bereits beim Ende der Beschattung aktiv sein**.

- **Sichtschutz angekündigt** – Höhe und Lamellenwinkel bleiben unverändert, auch wenn du im Raum das Licht einschaltest. Bereits offene Lamellen bleiben zunächst offen.
- **Sichtschutz aktiv** – Der Raffstore fährt direkt aus der bisherigen Stellung auf die eingestellte Sichtschutzhöhe und stellt den gewünschten Lamellenwinkel ein. Das Raumlicht öffnet die Lamellen nicht.
- **Nur Beschattung angekündigt** – Würde der Raffstore im hellen Normalbetrieb hochfahren, hält er seine Höhe. Eingeschaltetes Raumlicht kann jetzt die Lamellen öffnen. Sind beide Vorankündigungen aktiv, hat der Sichtschutz Vorrang.

## Diagnose und Grenzen

Im Texthelfer zeigt `G` die entscheidende Regel, `T` den Auslöser und `ZP` und `ZL` die Ziele für Position und Lamellen. Bei unerwartetem Stillstand zuerst Betriebsart, Kontaktstatus und Tagesfreigabe prüfen. Abweichungen innerhalb der Toleranz lösen keine Korrektur aus.

Die Lamellensteuerung setzt eine Winkelrückmeldung voraus. Die manuelle Erkennung über den Bewegungszustand benötigt einen Antrieb, der Öffnen und Schließen meldet. Bei fehlender Bewegungsmeldung können direkte Tastereingänge verwendet werden.

V3.0.5 durchlief 70 Prüfschritte an einem virtuellen Raffstore. Die Rückmeldungen und Laufzeiten des eigenen Antriebs müssen separat geprüft werden.
