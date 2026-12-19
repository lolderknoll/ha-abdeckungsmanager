# Abdeckungsmanager für Home Assistant

**V3.0.5** · [In Home Assistant importieren](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Flolderknoll%2Fha-abdeckungsmanager%2Fblob%2Fmain%2Fabdeckungsmanager_v3_0_5.yaml) · [Blueprint öffnen](abdeckungsmanager_v3_0_5.yaml) · [Änderungen](CHANGELOG.md)

## Du bestimmst, wann – der Abdeckungsmanager entscheidet, wie

Im Sommer möchtest du die Sonne aussperren, bevor sich das Wohnzimmer aufheizt. Im Winter kann dieselbe Sonne helfen, den Raum zu wärmen. Ob der Raffstore beschatten soll, hängt also auch davon ab, wie warm es drinnen ist und ob du gerade heizt.

**Die Regeln dafür legst du selbst in Home Assistant fest.** Du kannst eigene Helfer, Template-Sensoren und Automationen verwenden oder Signale aus bestehenden Integrationen übernehmen. Der Blueprint erhält für jeden Bedarf ein Ein/Aus-Signal. Er prüft, welche Anforderung Vorrang hat, und steuert den Raffstore oder das Rollo nach deinen Einstellungen.

| Signal an den Blueprint | Was du dafür auswerten kannst |
| --- | --- |
| Beschattung erforderlich | Sonnenstand an der jeweiligen Fassade, Raumtemperatur und Heizbetrieb |
| Sichtschutz erforderlich | Außenhelligkeit, Uhrzeit und Anwesenheit |
| Windalarm | Windgeschwindigkeit, Böenspitzen und Windrichtung gemäß den Vorgaben für deine Abdeckung |
| Brandalarm | Alarmzustand eines Rauchmelders oder einer Brandmeldeanlage |
| Hell | Helligkeit am Gebäude mit eigenen Schwellwerten für morgens und abends |
| Bald Beschattung | Zeitpunkt, zu dem die Sonne das Fenster erreichen wird |
| Bald Sichtschutz | Abnehmende Helligkeit vor Beginn des abendlichen Sichtschutzes |

### Warum ist der Raffstore heruntergefahren?

Meldet dein Helfer „Beschattung erforderlich“, kannst du in Home Assistant nachsehen, welche Messwerte und Bedingungen dazu geführt haben. Im Diagnosehelfer des Abdeckungsmanagers siehst du anschließend, welche Regel die Fahrt ausgelöst hat. Waren im hellen Normalbetrieb gleichzeitig Beschattung und Sichtschutz erforderlich, hat bei automatischer Raumvorgabe der Sichtschutz Vorrang.

Willst du im Winter mehr Sonnenwärme nutzen, änderst du die Bedingungen im Beschattungshelfer. Alle Raffstores, die diesen Helfer verwenden, übernehmen die neue Regel. Ihre individuellen Fahrhöhen und Lamellenwinkel bleiben erhalten.

## Welche Helfer kannst du gemeinsam nutzen?

Du installierst den Blueprint einmal und erstellst **für jede Abdeckung eine eigene Automation**. Bei Raffstores mit entsprechender Rückmeldung steuert der Blueprint Höhe und Lamellen getrennt.

- **Für das ganze Haus** kannst du denselben Hauszustand und dieselbe Tagesfreigabe verwenden. Gemeinsame Alarmsignale wählst du überall dort aus, wo sie gelten.
- **Pro Raum oder Fassade** kannst du die Beschattung passend zur Himmelsrichtung festlegen. Teile eine Raumvorgabe nur mit Abdeckungen, die gemeinsam reagieren sollen. Auch das Zurücksetzen betrifft dann alle, die diesen Helfer verwenden.
- **Pro Abdeckung** brauchst du eine eigene Betriebsart, eine eigene Ausführungssperre und einen eigenen Diagnosehelfer. Ordne nur die zugehörigen Taster und Fensterkontakte zu. Bei einer Fixverglasung kannst du das Kontaktfeld leer lassen.

## Schnellstart

### Direktimport

1. Klicke auf **[Abdeckungsmanager V3.0.5 in Home Assistant importieren](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Flolderknoll%2Fha-abdeckungsmanager%2Fblob%2Fmain%2Fabdeckungsmanager_v3_0_5.yaml)**. Gib bei Bedarf die Adresse deiner Home-Assistant-Instanz an.
2. Prüfe im Importdialog die Quelle und die Vorschau. Bestätige den Import. Damit ist die Vorlage verfügbar. Eine Automation für deinen Raffstore legst du anschließend selbst an.

### Manuelle Installation als Alternative

1. Öffne die [Blueprint-Datei](abdeckungsmanager_v3_0_5.yaml) und lade über **Download raw file** die YAML-Datei herunter. Der Blueprint gibt Home Assistant 2024.10.0 als Mindestversion an.
2. Speichere die Datei beispielsweise unter `/config/blueprints/automation/abdeckungsmanager_v3_0_5.yaml`. Du kannst auch einen eigenen Unterordner verwenden. Lade die Automationen neu.

### Erste Automation einrichten

1. Richte zunächst eine Abdeckung ein. Bereite die Helfer aus der Tabelle vor und erstelle aus dem Blueprint eine Automation. Übernimm die Schreibweise der Auswahlwerte genau.
2. Prüfe vor dem Aktivieren die Tagesfreigabe, die Fahrgrenzen, die Rückmeldungen und die Ziele für Brand und Wind. Deaktiviere die bisherige Steuerung dieser Abdeckung vor dem Wechsel. **V3.0.5 sendet Fahrbefehle direkt.**

> **Wichtig für den ersten Start** — Das Feld **Hell** ist optional. Bleibt es leer, gilt es als dunkel. Im Hausmodus `Normal` fährt die Abdeckung dann mit den Standardeinstellungen zu. Für den Tagesbetrieb wählst du hier zum Beispiel einen Binärsensor „Hell draußen“ aus. Bei mehreren Signalen genügt ein einziges `on`.

### Die zehn Pflichtfelder

| Feld im Blueprint | Was wählst du aus? |
| --- | --- |
| Abdeckung | Einen Raffstore oder ein Rollo mit Positionsrückmeldung. 0 % bedeutet geschlossen, 100 % offen. |
| Hauszustandsmodus | Auswahlliste mit `Normal`, `Morgen`, `Ruhe/Abend` und `Schlaf`. |
| Betriebsart | Auswahlliste mit `Automatik` und `Manuell`. |
| Benutzerzustand / Raumoverride | Auswahlliste mit `Automatik` und den gewünschten Zielen, etwa `Ganz offen`, `Beschattung`, `Sichtschutz` oder `Geschlossen`. |
| Brandalarm | Signal, das bei Brand auf `on` wechselt. |
| Windalarm | Signal, das bei Windalarm auf `on` wechselt. |
| Executor-Sperre | Ein/Aus-Helfer. Damit erkennt die Automation ihre eigenen Fahrten. |
| Beschattung erforderlich | Signal für den aktuellen Beschattungsbedarf am Fenster. |
| Sichtschutz erforderlich | Signal für den aktuellen Sichtschutzbedarf. |
| Diagnoseausgabe | Texthelfer mit einer maximalen Länge von 255 Zeichen. |

Für die Auswahllisten verwendest du `input_select`, für die Sperre `input_boolean` und für die Diagnose `input_text`. Die vier Pflichtfelder für Alarm und Bedarf sowie das Feld **Hell** akzeptieren `binary_sensor` oder `input_boolean`.

**Betriebsart oder Raumvorgabe?** Mit der Raumvorgabe `Sichtschutz` gibst du der Automatik ein Ziel vor. Mit der Betriebsart `Manuell` pausierst du die Komfortsteuerung. Brand, Wind und aktive Kontaktregeln bleiben vorrangig.

## Was passiert im Tagesverlauf?

Die Tabelle zeigt das Standardverhalten in Automatik ohne besondere Raumvorgabe, Vorankündigung, Kontakt oder Alarm.

| Hauszustand | Hell | Dunkel |
| --- | --- | --- |
| Morgen | Morgenstellung, standardmäßig Sichtschutz | Aktuelle Stellung halten |
| Normal | Sichtschutz vor Beschattung, sonst ganz hochfahren | Schließen |
| Ruhe/Abend | Abendstellung, standardmäßig Sichtschutz | Aktuelle Stellung halten |
| Schlaf | Schließen | Schließen |

**„Ganz offen“** steuert die Höhe. Soll die Automation zusätzlich den Lamellenwinkel öffnen, wähle dort, wo es angeboten wird, **„Ganz offen + Lamellen offen“**.

## Konfigurationsbeispiele

### Kinderzimmer am Morgen geschlossen lassen

Draußen wird es hell, aber die Kinder schlafen noch. Wähle als **Morgenstellung nach Tagesfreigabe** die Option **„Geschlossen“**. Solange der Hauszustand `Morgen` ist, bleibt der Raffstore auch bei Tageslicht geschlossen. Erst beim Wechsel zu `Normal` entscheidet die Tagesregel, ob er hochfährt, beschattet oder Sichtschutz bietet. Höherrangige Regeln bleiben wirksam.

### Abends schließen, bevor die Kinder schlafen

Wenn im Nachbarzimmer erst zur Schlafenszeit der Raffstore herunterfährt, kann das die Kinder wieder aufwecken. Du kannst deshalb den Zeitpunkt der Fahrt und den Zeitpunkt der Rücksetzung getrennt festlegen.

1. Aktiviere **„Bei Ruhe/Abend schließen (Obergeschoss)“** für die betroffenen Abdeckungen. In Automatik schließen sie bereits beim Wechsel zu `Ruhe/Abend`, auch wenn es noch hell ist. Eine abweichende Raumvorgabe bleibt gespeichert.
2. Wähle unter **„Benutzerzustand / Raumoverride zurücksetzen“** die Option **„Bei Schlafbeginn“**. Erst beim Wechsel zu `Schlaf` springt die Raumvorgabe auf `Automatik` zurück. Ist die Abdeckung schon in der Schlafstellung, entfällt eine weitere Fahrt.

Ohne die erste Option hält die Abendregel bei Dunkelheit die aktuelle Stellung, sofern keine Raumvorgabe greift. Die Rücksetzung der Betriebsart `Manuell` bei Schlafbeginn lässt sich separat einstellen.

### Von der Beschattung zum abendlichen Sichtschutz

Am späten Nachmittag endet die Beschattung. Es ist noch hell und im Hauszustand `Normal` würde der Raffstore ganz hochfahren. Kurz darauf müsste er für den Sichtschutz wieder herunterfahren. Mit diesen Einstellungen vermeidest du die Zwischenfahrt.

1. Wähle unter **„Bald Sichtschutz“** ein Signal, das **schon vor dem Ende der Beschattung** einschaltet und bis zum Beginn des Sichtschutzes aktiv bleibt.
2. Wähle unter **„Verhalten bei aktivem Übergang“** die Option **„Position und Lamellen beibehalten“**.
3. Wenn der Sichtschutz tatsächlich beginnen soll, muss **„Sichtschutz erforderlich“** einschalten. Die Vorankündigung allein schließt bereits offene Lamellen nicht.

In diesem Beispiel fährt der Raffstore direkt von der Beschattungsstellung in die Sichtschutzstellung.

| Ereignis | Höhe | Lamellen |
| --- | ---: | ---: |
| Die Beschattung endet, „Bald Sichtschutz“ ist bereits aktiv. | 30 % | 35 % |
| Du schaltest das Raumlicht ein. | 30 % | 35 % |
| „Sichtschutz erforderlich“ wird aktiv. | 15 % | 10 % |

**Wann darf Licht die Lamellen öffnen?** Wenn nur „Bald Beschattung“ aktiv ist, kann eingeschaltetes Raumlicht während des Übergangs die Lamellen öffnen, ohne den Raffstore hochzufahren. Wähle dafür die Leuchten aus und aktiviere **„Bei Licht vor Beschattung die Lamellen öffnen“**. Sobald auch Sichtschutz angekündigt ist, hat dieser Vorrang. Bei aktivem oder als Raumvorgabe gewähltem Sichtschutz öffnet die Lichtregel die Lamellen ebenfalls nicht.

Die Voreinstellung **„Position halten, Lamellen öffnen“** öffnet die Lamellen bei bevorstehender Beschattung bereits ohne Raumlicht. Für das Beispiel oben ist deshalb bewusst die andere Halteoption gewählt.

### Fenster nachts offen lassen

Ist ein Kontakt zugeordnet und **„Kontakte in Schlaf“** ausgeschaltet, verhindert ein offenes Fenster weiterhin das Absenken. Der Raffstore fährt dabei nicht von selbst auf eine Mindesthöhe. Soll er zum Lüften aktiv öffnen, aktiviere die Kontaktregel auch für `Schlaf` und lege die gewünschte Mindestöffnung fest.

## Welche Regel gewinnt?

Die höchste zutreffende Priorität entscheidet. Bei gleichzeitigem Bedarf im hellen Normalbetrieb gewinnt beispielsweise der Sichtschutz mit 20 vor der Beschattung mit 15. Eine Raumvorgabe mit 30 kann beide übersteuern.

| Priorität | Regel |
| ---: | --- |
| 100 | Brandalarm |
| 90 | Windalarm |
| 80 | Aktive Kontaktregel oder unbekannter Kontaktstatus |
| 70 | Manuelle Betriebsart |
| 60 | Schlaf |
| 56 | Erzwungene Abendschließung |
| 55 | Raumvorgabe bei Ruhe/Abend |
| 50 | Abendstellung |
| 45 | Morgenstellung |
| 40 | Normal bei Dunkelheit |
| 30 | Raumvorgabe im hellen Normalbetrieb |
| 20 | Sichtschutz |
| 15 | Beschattung |
| 10 | Grundstellung im hellen Normalbetrieb |

Bei unklarem Kontaktstatus hält die Komfortsteuerung die Stellung. Fehlen notwendige Sensordaten, kann die Automation eine Fahrt zurückhalten. Den Grund findest du in der Diagnose.

## Diagnose und Grenzen

| Beobachtung | Was prüfst du zuerst? |
| --- | --- |
| Der Raffstore schließt tagsüber. | Ist unter **Hell** ein Signal ausgewählt und aktuell eingeschaltet? Welche Regel zeigt die Diagnose? |
| Der Raffstore fährt nach dem Beschatten kurz hoch. | War **Bald Sichtschutz** schon aktiv, als die Beschattung endete? Ist der Übergang aktiviert? |
| Der Raffstore reagiert nicht auf die Tagesregel. | Prüfe Betriebsart, Hauszustand, Raumvorgabe, Kontakt und Alarme. Kleine Abweichungen innerhalb der Toleranz lösen keine Korrektur aus. |
| Die manuelle Bedienung wird nicht erkannt. | Für „Soll-Ist“ muss der Antrieb `opening` oder `closing` melden. Alternativ kannst du die direkten Tastereingänge auswählen. |
| Nur die Höhe verändert sich. | Prüfe, ob das Ziel die Lamellen einschließt und der Antrieb den Lamellenwinkel zurückmeldet. |

Im Diagnosehelfer steht `G` für die entscheidende Regel, `T` für den Auslöser, `ZP` für die Zielhöhe und `ZL` für den Zielwert der Lamellen. Je nach Ergebnis zeigt der Helfer auch einen kurzen Grund für das Halten oder eine gesperrte Fahrt.

**Testumfang** — V3.0.5 hat 70 Prüfschritte an einem virtuellen Raffstore bestanden. Prüfe die Rückmeldungen, Laufzeiten und Lamellenwerte an deinem eigenen Antrieb.

## Lizenz

Copyright (c) 2026 lolderknoll. Die [MIT-Lizenz](LICENSE) erlaubt auch die kommerzielle Nutzung und Weiterentwicklung. Wenn du Kopien oder wesentliche Teile weitergibst, behalte den Urheberrechts- und Lizenzhinweis bei.
