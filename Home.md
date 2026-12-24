**openwehr** – openwehr ist eine Web-App für Freiwillige Feuerwehren: ein gemeinsamer Kern (Anmeldung, Kameraden, Startseite, Benachrichtigungen, Admin-Bereich) und Module, die jede Wehr einzeln einschaltet. Die Bedienung ist für das Handy gemacht, die Anmeldung läuft ohne Passwort über einen Link per E-Mail. Oberfläche und E-Mails sind deutsch. **Demo:** Unter [demo.openwehr.de](https://demo.openwehr.de) lässt sich openwehr ohne Installation und ohne E-Mail-Adresse ausprobieren. Auf der Anmeldeseite wählt man eine Rolle (Wehrführung mit Admin-Bereich, Kamerad, Gerätewart, Jugendwartin, Elternteil) und sieht die erfundene FF Musterstadt mit allen Modulen. Mails und Push gehen dort nicht raus, und jede Nacht wird alles auf die Beispieldaten zurückgesetzt. Was Besucher eintragen, sehen alle anderen Besucher bis dahin, deshalb bitte keine echten Daten eingeben. Wie man eine eigene Demo aufsetzt, steht unter [Demo-Instanz](Installation#11-demo-instanz-optional).

Dieses Wiki beschreibt, was openwehr kann und wie es eingerichtet wird – für Wehrführung, Admins, Rollenträger und Mitglieder. Stand: **V.0.9.21**. Die Grundlage ist das [Handbuch](https://github.com/roberteinsle/openwehr/blob/main/HANDBUCH.md) im Repository; bei Abweichungen gilt es.

**Fragen, Ideen und Austausch:** im [Forum auf openwehr.de](https://www.openwehr.de/forum) – Antworten helfen auch anderen Wehren. Bestätigte Fehler bitte als [Issue](https://github.com/roberteinsle/openwehr/issues/new/choose).

## Einstieg
- [[Installation]] – Server, Coolify, Datenbank, erste Schritte, Updates und Sicherungen
- [[Konfiguration]] – Umgebungsvariablen
- [[Karten einrichten|Karten-einrichten]] – Hydranten, Objekte und Alarmkarte ohne Schlüssel, Google freiwillig
- [[Erste Schritte auf dem Handy|Erste-Schritte-auf-dem-Handy]] – für Kameraden: App aufs Handy, anmelden, Passkey, Push
- [[Startseite und Navigation|Startseite-und-Navigation]] – Startseite, Suche, Glocke, Modulleiste, Personalakte
- [[Anmeldung und Profil|Anmeldung-und-Profil]] – Login ohne Passwort, Profil, Feedback
- [[Admin-Bereich]] – Kameraden, Abteilungen, Funktionen, Module, Wachen-Monitor, E-Mail-Texte, Logs
- [[Datenschutz für Betreiber|Datenschutz-für-Betreiber]] – Pflichten der Wehr, Kinder und Jugendliche, Vorlage für die Datenschutzhinweise
- [[Sicherheit]] – Updates, Prüfungen, Lücken melden

## Module im Überblick
| Modul | Wofür | Rollen im Modul |
|---|---|---|
| [Fahrzeugbuchung](Fahrzeugbuchung) | Fahrzeuge (z. B. MTW, Anhänger) im gemeinsamen Kalender reservieren; bei Überschneidungen entscheidet ein Entscheider; Fahrzeug-Monitor | Entscheider |
| [Kleiderkammer](Kleiderkammer) | Lager mit Zugang (PSA einzeln mit Code, Massenartikel als Anzahl), Ausgabe und Rücknahme der Bekleidung, Größen, QR-Etiketten, Inventar mit Netto-/Bruttopreisen als PDF und Excel | Kleiderwart |
| [Mängelmanagement](Mängelmanagement) | Mängel per QR-Code melden, bearbeiten und bis zur Erledigung verfolgen | Verantwortlicher |
| [Schichtplan](Schichtplan) | Arbeitsdienste, Feste und Stände: Schichten gerecht verteilen oder Mitglieder selbst eintragen lassen (mit Genehmigung, Zielgruppe und Erinnerung) | Schichtplaner |
| [Mitteilungen](Mitteilungen) | Nachrichten der Wehrführung an Abteilungen oder Funktionen, mit Anhängen und Lesebestätigung, wichtige ganz oben auf der Startseite | Redakteur |
| [Lehrgänge & Qualifikationen](Lehrgänge-und-Qualifikationen) | Interesse an Lehrgängen des Kreises melden (fox112), Anmeldung über die Ausbildungsleitung, Lehrgangsplan, absolvierte Lehrgänge mit Nachtragen, Personalakte | Ausbildungsleiter, Wehrführung |
| [Übungsdienstplaner](Übungsdienstplaner) | Wer welchen Übungsdienst mit welchem Thema übernimmt – für Vorstand und die Planer der Abteilungen (z. B. Jugendfeuerwehr), mit Tausch unter den Verantwortlichen und Fahrzeugbuchung; jeder Dienst steht ohne Thema mit Ort, Kleidung und Zielgruppe im Kalender der Kameraden | Übungsdienstplaner |
| [Einsatzbericht](Einsatzbericht) | Einsätze digital erfassen und freigeben, Besatzung und Stärke, DIVERA-24/7-Anbindung, Lagemeldungen, Jahresstatistik, Jahresbericht | Einsatzleiter, Wehrführung |
| [Kalender & Termine](Kalender-und-Termine) | Übungen, Dienste und Veranstaltungen mit Zielgruppe, Ort mit Navigation, Kleidung und Rückmeldung, Terminabfragen, Abo für den eigenen Kalender | Terminverwalter |
| [Ausrüstungsverwaltung](Ausrüstungsverwaltung) | Geräte, Prüffristen, Ausleihe, Rückrufe und Beladeplan; Geräteinfo per QR-Code auch ohne Login (zuschaltbar) | Gerätewart |
| [Budget & Finanzen](Budget-und-Finanzen) | Ausgaben mit Beleg und Genehmigung, Buchungen und Export; Budgets je Kostenstelle und Jahresabschluss abschaltbar | Kassenwart, Wehrführung |
| [Verbandbuch & Vorfälle](Verbandbuch-und-Vorfälle) | Verletzungen, Unfälle und Vorfälle nach DGUV 204-021 dokumentieren, mit Unterschrift auf dem Bildschirm, verschlüsselt und mit Löschfrist | Sicherheitsbeauftragter, Wehrführung |
| [Expositionen (Gefahrstoffe)](Expositionen) | Gefahrstoff-Expositionen nach Einsatz und Übung erfassen, für die Besatzung aus dem Einsatzbericht, verschlüsselt, 40 Jahre aufbewahrt, Meldeliste für die DGUV-ZED | Expositionsbeauftragter |
| [Gefahrstoffe](Gefahrstoffe) | Warntafel lesen: Gefahrnummern des ADR mit Bedeutung, Gefahrenmatrix (AAAA-C-EEEE) zum Antippen, GAMS; auch ohne Netz, im Einsatzbericht bei Gefahrstoff-Einsätzen | – |
| [Führerscheine](Führerscheine) | Führerscheinkontrolle per Foto, Klassen und Feuerwehr-Fahrberechtigung mit Fristen, wer welches Fahrzeug fahren darf | Führerscheinprüfer |
| [Unterweisungen](Unterweisungen) | Unterweisungen und Einweisungen mit Fristen, Unterschrift auf dem Tablet, Nachweis, Qualifikations-Kürzel | Unterweisungsbeauftragter |
| [Wartungsmanagement](Wartungsmanagement) | Prüf- und Wartungsverwaltung für die Geräte der Ausrüstungsverwaltung: Vorlagen mit Intervall und Checkliste, fällige Wartungen, unterschriebene Prüfprotokolle als PDF, Fachfirmen, Prüfer-IDs, Zeit und Kosten | Gerätewart, Prüfer |
| [Atemschutzüberwachung](Atemschutzüberwachung) | Trupps im Einsatz mit Uhr, Drücken, Rückzugsdruck und Warnungen (FwDV 7), Registrierung per RFID, G26.3, Unterweisung und Belastungsübung der Geräteträger, Protokoll als PDF und im Einsatzbericht | Atemschutzwart, Überwacher |
| [Fahrzeugverwaltung & Flotte](Fahrzeugverwaltung-und-Flotte) | Fahrzeugprofile mit Stammdaten und Ausstattung, Status und Verfügbarkeit, Werkstattzeiten (sperren die Fahrzeugbuchung), Fristen wie HU/SP/UVV mit Dokumentation, Einsätze und Buchungen je Fahrzeug | Fahrzeugwart |
| [Fahrtenbuch](Fahrtenbuch) | Fahrten mit Start/Ziel, Kilometerstand und Zweck am Handy, automatisch mit Buchung und Einsatz verknüpft, Tanken und Verbrauch, Auswertung und Export für Steuer und Versicherung | Fahrtenbuchwart |
| [Wasserkarte & Hydranten](Wasserkarte-und-Hydranten) | Alle Löschwasserquellen auf der Karte mit Status und Leistung, Mängel melden, Prüffristen, CSV-Import; im Einsatz die nächsten Quellen zur Einsatzstelle | Hydrantenwart |
| [Objektpläne & Brandschutzunterlagen](Objektpläne-und-Brandschutzunterlagen) | Feuerwehrpläne, Objektpläne und Brandschutzunterlagen je Objekt mit Versionen; bei Alarm die Pläne der Einsatzstelle per GPS, offline verfügbar | Planverwalter |
| [Personalverwaltung](Personalverwaltung) | Eigener Bereich für Personalverwalter (kein Admin nötig): Anschrift, Geburtsdatum, Mobilnummer zuschaltbar mit Selbstpflege, Diensthistorie, die sich selbst schreibt, mit Ereignissen und Nachweisen, anrechenbare Dienstzeit, Ehrungen nach Dienstjahren, Dienstausweis (auch digital), Änderungswünsche der Kameraden, Dienstbeteiligung; Zugriff je Abteilung | Personalverwalter |
| [Schlüsselverwaltung](Schlüsselverwaltung) | Schlüssel, Transponder und Karten mit dem, was sie schließen (Ort, Fahrzeug, Objekt), Ausgabe mit unterschriebener Schlüsselquittung, Rückgabefristen, Verlust, QR-Etikett | Schlüsselwart |
| [Anmeldungen & Einverständnisse](Anmeldungen-und-Einverständnisse) | Anmeldungen für Fahrten, Zeltlager und Veranstaltungen mit eigenen Feldern (Allergien, Schwimmer, Notfallnummer, Fotoerlaubnis …) und Einverständniserklärung, Unterschrift am Bildschirm – bei Kindern durch die Eltern im Eltern-Bereich –, Betreuer mit eigener Namensliste, Teilnehmerliste zum Drucken und als PDF per Mail, Infomappe und weitere Dateien; Gesundheitsangaben verschlüsselt und nach der Veranstaltung gelöscht | Organisator |
| [Aufgaben](Aufgaben) | Aufgaben mit Zuständigen und Fälligkeitsdatum verteilen, optional zu einer Veranstaltung (Termin oder Anmeldung), mit Glocke, Push und Mail, Erinnerung vor und nach der Frist und „Erledigt“ je Person mit Notiz – Mail an Ersteller und Vorstand bzw. Jugendwart; „Meine Aufgaben“ auf der Startseite | Aufgabenverteiler |
| [Warnungen](Warnungen) | Amtliche Warnungen für euer Gebiet: NINA (MoWaS, KATWARN, Polizei, Hochwasser …) für den Landkreis, Unwetter vom DWD ab Stufe 3 und der Messwert einer Radioaktivitäts-Messstelle über eurer Schwelle – als Kachel unter den Mitteilungen, Feld für den Wachen-Monitor, Glocke und Push für alle (abschaltbar), Mail ab Stufe 4 | – |

Jedes Modul ist nach der Installation **ausgeschaltet**. Ein Admin schaltet es unter Admin → Module ein (einzeln oder mit einer **Vorlage nach Wehrgröße**) und gibt es einzelnen Kameraden oder allen frei; die Rollen vergibt er dort ebenfalls. Admins dürfen in jedem Modul alles. Die Details zu Kern und Modulen stehen unten, die Einrichtung unter [Installation](Installation). Dieses Handbuch ist die Grundlage des [Wikis](https://github.com/roberteinsle/openwehr/wiki); einen kurzen Überblick gibt die [README](https://github.com/roberteinsle/openwehr/blob/main/README.md).

Weitere Infos: [[Über openwehr|Über-openwehr]] (Technik, Lizenz, Ideen) · [Releases](https://github.com/roberteinsle/openwehr/releases) · [www.openwehr.de](https://www.openwehr.de)
