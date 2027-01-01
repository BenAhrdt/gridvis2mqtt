# Changelog

## [0.5.0] - 2027-01-01

- Home-Assistant-Discovery klassifiziert allgemeine `ActiveEnergy`/Wirkarbeit als `total`; nur richtungsbezogene Wirk- und Blindarbeitszähler bleiben `total_increasing`.
- Wasser-, Gas-, allgemeine Volumen-, Durchfluss-, Füllstands- und Niederschlagsmesswerte erhalten passende Home-Assistant-Geräte- und State-Klassen.
- Historische Verbrauchswerte bleiben als Zeitraumsummen `total`; `ApparentEnergy` behält ohne nicht unterstützte HA-Geräteklasse einen kumulativen State.
- Historische Verbrauchsaggregation erkennt neben elektrischer Energie auch Verbrauchs-/Zählerbezeichnungen für sonstige Medien.
- Web-Updates installieren jetzt den exakt geprüften GitHub-Release-Tag statt beliebiger Upstream-Branch-Commits.
- Die Release-Version wird über den bestehenden GitHub-Action-Workflow aus dem passenden `v<version>`-Tag veröffentlicht.

## [0.4.13] - 2026-10-29

- Live-, Historien- und Discovery-Pfade klonen pro Messwert nicht mehr die vollständige Laufzeitkonfiguration inklusive retained Discoveries, sondern verwenden einen kleinen öffentlichen Konfigurations-Snapshot.
- Livewerte werden bei mehreren verbundenen MQTT-Brokern je Projekt und Messwert nur einmal aus GridVis geladen und anschließend brokerbezogen veröffentlicht.
- Unveränderte Live-Discovery-Metadaten werden zwischengespeichert; pro Zyklus werden nur die State-Werte aktualisiert. MQTT-State-Publishes bleiben topic- und payload-kompatibel, werden intern begrenzt parallel versendet und nur noch zyklusweise protokolliert.

## [0.4.12] - 2026-10-29

- Das Logbuch verwaltet seine maximal 5.000 Einträge jetzt mit einem verzögerten Ring-/Prefix-Buffer statt bei jedem neuen Ereignis das gesamte Array am Anfang zu verschieben. Dadurch sinkt der CPU-Aufwand bei vielen API- und MQTT-Logeinträgen deutlich.

## [0.4.11] - 2026-10-29

- Gebündelte GridVis-Liveantworten werden pro Projekt nur einmal normalisiert und danach per Lookup den Messwerten zugeordnet; MQTT-Topics, Payloads und das 2-Sekunden-Intervall bleiben unverändert.
- Der Linux-Prozessname wird als `gridvis2mqtt` gesetzt, damit der Dienst in `top`, `htop` und `ps` leichter erkennbar ist.

## [0.4.10] - 2026-10-27

- Der Geräte-Standardzyklus für Live-Werte wird jetzt pro Projekt und Gerät gespeichert, statt beim Ändern alle Geräte zu beeinflussen.
- Geräte ohne eigenen Zyklus verwenden weiterhin den globalen Fallback; beim Gerätewechsel wird der jeweils konfigurierte Zyklus wieder angezeigt.
- Der Backend-Live-Scheduler, die MQTT-Übersicht und die Zustandsnormalisierung berücksichtigen diese gerätespezifische Einstellung einschließlich „Manuell“.

## [0.4.9] - 2026-10-27

- Geräte können pro Projekt optional mit einem eigenen Anzeigenamen versehen werden.
- Eigene Gerätenamen werden in der Geräteübersicht, den Gerätedetails und der MQTT-/Home-Assistant-Discovery verwendet; Geräte-IDs, Topics und `unique_id` bleiben stabil.
- Der eigene Gerätename wird im Backend-Gerätezustand gespeichert und bleibt bei GridVis-Refreshes sowie Neustarts erhalten. Ein leeres Feld stellt den GridVis-Namen wieder her.

## [0.4.8] - 2026-10-27

- Messwerte können pro Projekt, Gerät und Messwert optional mit einem eigenen Anzeigenamen versehen werden.
- Der eigene Anzeigename wird in den Live-/Historienkacheln, der Schnellübersicht und der Home-Assistant-Discovery verwendet; API-Wert, State-Topic und `unique_id` bleiben stabil.
- Die Anzeigeeinstellung wird im Backend-Gerätezustand gespeichert und bleibt dadurch auch nach Neustart sowie bei späteren MQTT-Abrufen erhalten.

## [0.4.7] - 2026-10-27

- Historische MQTT-State-Werte werden standardmäßig retained veröffentlicht; Livewerte bleiben standardmäßig nicht retained.
- Aktive historische Jobs ohne Backend-Cache werden nach einem State-Commit sofort aus GridVis geladen, statt bis zum nächsten regulären Zyklus zu warten.
- Leere oder HTTP-204-Historienantworten löschen zuvor retained veröffentlichte State-Werte mit einer leeren retained Payload.
- Tests decken das Löschen eines retained State-Werts bei leerer Historienquelle ab.

## [0.4.6] - 2026-10-27

- Die Übersicht zeigt jetzt die Laufzeitressourcen des Node-Prozesses: Prozess-CPU, residenten RAM (RSS), V8-Heap, externen Speicher und Laufzeit.
- CPU und RAM werden zusätzlich kompakt neben dem GridVis2MQTT-Logo in der Kopfzeile angezeigt und auf kleinen Bildschirmen ausgeblendet.
- Der bestehende `/api/status`-Endpunkt liefert die Laufzeitwerte ohne zusätzliche aggressive Browser-Abfrage.

## [0.4.5] - 2026-10-14

- Die MQTT-Übersicht aktualisiert Livewerte jetzt automatisch im angezeigten 2-Sekunden-Zyklus.
- Parallele Übersichtsabfragen werden verhindert; im Hintergrund bzw. bei ausgeblendetem Tab wird nicht unnötig gepollt.

## [0.4.4] - 2026-10-14

- MQTT-Übersicht und Home-Assistant-Discovery verwenden jetzt zuverlässig den konfigurierten GridVis-Gerätenamen statt nur der Geräte-ID.
- Gewrappte GridVis-Geräteantworten werden im Backend-Cache berücksichtigt; bestehende MQTT-Discoveries werden beim Aktualisieren der Geräteliste mit den korrekten Namen neu veröffentlicht.

## [0.4.3] - 2026-10-07

- Die Debian-13-Erstinstallation ist in einzelne kopierbare Bash-Schritte aufgeteilt und installiert Node.js 24.
- GitHub Actions testet die Anwendung zusätzlich mit Node.js 24.

## [0.4.2] - 2026-10-07

- Die README dokumentiert jetzt eine vollständige Erstinstallation auf Debian 13 mit Systempaketen, Git-Clone, `install.sh`, systemd-Prüfung und dem anschließenden Webzugriff.

## [0.4.1] - 2026-10-07

- GitHub Actions prüft Pull Requests, `main`-Pushes und `v*`-Tags mit Node.js- und Bash-Tests; nach einem erfolgreichen Tag-Lauf wird die veröffentlichte GitHub-Release automatisch aus dem passenden Changelog-Abschnitt erzeugt.
- Die README weist ausdrücklich darauf hin, dass GridVis2MQTT kein Produkt von Janitza electronics GmbH ist und keine Verbindung zu Janitza besteht.

## [0.4.0] - 2026-10-07

- Die Updateprüfung verwendet bei einem GitHub-Remote die aktuelle GitHub-Release und vergleicht deren SemVer-Version mit der installierten Anwendung.
- Administratoren können eine verfügbare Release direkt in den Einstellungen starten. Download, Installation, Abhängigkeiten, Neustart und Erreichbarkeit werden mit Fortschritt und aktuellem Status angezeigt.
- Nach einem erfolgreichen Web-Update lädt die Oberfläche automatisch einmal neu. Laufzeitdaten werden vor dem Update gesichert.
- Das Changelog und die Release-Empfehlung folgen jetzt einer nachvollziehbaren SemVer-/GitHub-Release-Struktur.

## [0.3.11] - 2026-09-26

- Historische Standardeinstellungen werden jetzt pro Gerät gespeichert. Zyklus, Versatz, Standard-Zeitbereiche und Vergleichszeiträume eines Geräts beeinflussen nur dieses Gerät; individuelle Messwert-Einstellungen überschreiben weiterhin die Gerätewerte.
- Der Backend-Historienplaner berücksichtigt die unterschiedlichen Gerätezyklen und Versätze auch beim MQTT-Publishing.

## [0.3.10] - 2026-09-26

- Der reguläre historische MQTT-Zyklus veröffentlicht Messwerte mit dem kleinsten konfigurierten Intervall auch dann, wenn ein Start- oder Reconnect-Abruf kurz zuvor bereits einen Cachewert geladen hat. Dadurch wird der erste planmäßige Zyklus nicht mehr fälschlich mit `dueJobs: 0` übersprungen.
- Der manuelle Historienabruf wartet jetzt auf einen laufenden Anzeigeabruf, statt den MQTT-Abruf stillschweigend zu verwerfen.

## [0.3.9] - 2026-09-26

- Das Deaktivieren von „MQTT aktiv“ löscht die Discovery nicht mehr. Die Entität bleibt vorhanden und erhält `offline` über ihr Availability-Topic; Werte werden während der Deaktivierung nicht veröffentlicht.
- Alte Zustände mit nur einer aktiven MQTT-Zuordnung werden beim nächsten Geräte-State-Commit vorsichtig um die fehlende Discovery-Zuordnung ergänzt. Das vollständige Entfernen eines Messwerts löscht die Discovery weiterhin.

## [0.3.8] - 2026-09-26

- GridVis-Basic-Authentifizierung ist jetzt eine ausdrückliche Einstellung und standardmäßig deaktiviert. Ohne aktivierte Option oder ohne Benutzername wird kein `Authorization`-Header gesendet.
- Die GridVis-Verbindungsseite erklärt die Authentifizierungsoption und übernimmt sie auch beim Verbindungstest.

## [0.3.7] - 2026-09-26

- Der MQTT-Startup-Sync vereinigt jetzt Discovery- und aktive MQTT-Zuordnungen. Dadurch erhalten alle aktiven Live- und historischen Messwerte beim Brokerstart Discovery und anschließend ihre Werte, auch wenn ältere Zustände die beiden Zuordnungstabellen nicht vollständig synchron gespeichert haben.

## [0.3.6] - 2026-09-26

- Historische Werte werden nach dem Aktivieren ihrer Discovery erneut aus GridVis geladen, auch wenn der zugehörige Scheduler-Job bereits vorher bekannt war.
- Der Übergang von fehlender/offline Discovery zu online löst jetzt einen gezielten seriellen Historienabruf aus; dadurch bleiben neu angelegte historische Entitäten nicht mehr ohne Wert.

## [0.3.5] - 2026-09-26

- Direkte Änderungen an historischen Auswahlen invalidieren jetzt laufende alte Browser-Abfragen, damit deaktivierte Messwerte nicht selbstständig wieder aktiviert werden.
- Verzögerte Discovery-Publish-Anfragen werden serverseitig gegen den aktuell gespeicherten MQTT-Status geprüft und können keine deaktivierten Messwerte wieder anlegen.
- Zusätzliche Discovery-Logdaten zeigen angeforderte, veröffentlichte, vorgemerkte und wegen eines inaktiven Zustands übersprungene Nachrichten.

## [0.3.4] - 2026-09-26

- Offene Browser-State-Commits werden vor Broker-Verbindung und manuellem Historienabruf abgewartet.
- Das Wiederanhaken eines historischen Messwerts veröffentlicht seine MQTT-Discovery nach dem Backend-Commit explizit erneut.
- Discovery-Synchronisierungen protokollieren jetzt auch „keine Änderung“ und „kein verbundener Broker“ eindeutig.

## [0.3.3] - 2026-09-26

- Broker-Reconnects veröffentlichen Discovery und bereits gecachte Live-/Historienwerte sofort aus dem Backend, ohne auf eine geöffnete Geräteseite zu warten.
- Bei einem Reconnect werden nur Werte ohne Backend-Cache initial aus GridVis geladen; ein vollständiger erzwungener Historienabruf und ein zusätzlicher Geräteinformationsscan entfallen.
- Historienabrufe bleiben aggregierte `histenergy`-Anfragen ohne `timebase`; dies wird zusätzlich im Logbuch des Broker-Syncs dokumentiert.
- Der MQTT-Verbindungsstatus wird aus dem tatsächlichen Backend-Laufzeitstatus angezeigt und bleibt beim Neurendern der Verbindungsseite erhalten.
- Erfolgreiche Einzeltests, Verbindungsaufbau, Wiederverbindung, Trennung und Verbindungsfehler werden in der Brokerkarte korrekt unterschieden.

## [0.3.2] - 2026-09-26

- Der manuelle Historienabruf aktualisiert die aktiven Historienwerte des geöffneten Geräts jetzt über die Backend-Queue und veröffentlicht sie anschließend per MQTT.
- Der manuelle Live-Abruf umgeht den Live-Cache und fragt die Werte frisch aus GridVis ab, bevor aktive Werte veröffentlicht werden.
- Verspätete Discovery-Löschungen können eine zwischenzeitlich wieder aktivierte Entität nicht mehr löschen; der Zustand des Backends ist maßgeblich.
- Beim Entfernen eines Messwerts wird der gespeicherte Gerätezustand vor der Discovery-Bereinigung abgewartet.
- Broker-Verbindungsaktionen stehen unterhalb des Passwortfelds.

## [0.3.1] - 2026-09-26

- GridVis und einzelne MQTT-Broker können in der Oberfläche ausdrücklich getrennt und wieder verbunden werden.
- Eine getrennte GridVis-Verbindung stoppt automatische Live-, Historien- und Geräteinformationsabfragen sowie MQTT-Veröffentlichungen; laufende GridVis-Anfragen werden abgebrochen.
- Der getrennte Zustand wird gespeichert und bleibt auch nach einem Neustart erhalten.
- Zusätzliche Logbuch-Einträge dokumentieren manuelle Verbindungen, Trennungen und übersprungene Veröffentlichungen.

## [0.3.0] - 2026-09-26

- Neue Verwaltungskategorie „Einstellungen“ für Profil, Benutzerverwaltung, Backup/Restore und Updateprüfung.
- Eigenes Benutzerprofil kann den Benutzernamen und das Passwort ändern; das aktuelle Passwort muss bestätigt werden.
- Administratoren können Benutzer anlegen, Passwörter zurücksetzen und Benutzer entfernen.
- Die bisherige Einzelbenutzer-Authentifizierung wird beim ersten Zugriff automatisch in das neue Mehrbenutzerformat migriert.
- README um die tatsächlich verwendeten GridVis-REST-Ressourcen, den gebündelten `onlinevalues`-Aufruf und den manuellen Transfer auf einen Produktiv-LXC ergänzt.
- Installationsskript kopiert keine produktiven Konfigurations-, Zustands- oder Authentifizierungsdateien aus dem Quellordner.
- Installationsskript startet einen bereits laufenden Dienst bei einem Update zuverlässig neu; unbekannte API-Endpunkte werden im Logbuch protokolliert.
- Oberfläche auf ein einheitliches helles, Janitza-inspiriertes Design umgestellt; der Dark Mode wurde entfernt.
- Schwarzer Header und Navigationsrahmen beibehalten, den Übergang zur abgerundeten Arbeitsfläche optisch bereinigt.
- Der Button „Historische Werte abrufen“ aktualisiert nur die Anzeige; MQTT-historische Werte werden ausschließlich durch den Backend-Zyklus veröffentlicht.
- Historien-Scheduler und MQTT-Verbindungsaufbau protokollieren jetzt auch übersprungene Jobs, fehlende Verbindungen, Discovery-Filter, Leerantworten und Veröffentlichungsfehler im Logbuch.

## [0.2.0] - 2026-09-26

- Login für die Weboberfläche mit initialem Benutzer `admin`.
- Startpasswort `gridvis2mqtt` muss beim ersten Login geändert werden.
- Backup und Restore der MQTT-Zuordnungen, Messwertauswahl und Anwendungseinstellungen.
- Verbindungsdaten sind beim Backup optional und standardmäßig ausgeschlossen.
- Historische Werte werden über `histenergy` ohne `timebase` aggregiert abgefragt.
- Periodische DeviceInfo-Aktualisierung bleibt auf MQTT-aktive Geräte begrenzt.
- Grundgerüst für reproduzierbare Installation über `install.sh` und Updates über `update.sh`.
- Git-Update-Check in den Einstellungen; der eigentliche Web-Update-Start bleibt bis zur Freigabe eines vertrauenswürdigen Remotes bewusst deaktiviert.
- Die Geräte-Icon-API kann separat ohne Web-Login für Home Assistant freigegeben werden.
