# Matucana – ScienceHub auf dem Smartphone (Prototyp, Schnittstelle „Maurice 0.010“)

Web-App ohne App-Store: im Handy-Browser öffnen und „Zum Startbildschirm hinzufügen“. Sie spricht direkt mit dem Datenbankserver
(Supabase), ohne VPN und ohne Netzlaufwerk.

**Funktionen:**
- **Verbrauch melden** (Parodia): Chemikalie suchen, Gebinde wählen, Menge eingeben.
- **DC-Foto** (Rhipsalis): Platte fotografieren. Das Handy verkleinert das Foto auf höchstens 2400 px. In Echinopsis erscheint es
  unter Rhipsalis → DC als Entwurf zum Prüfen.

- **Etikett mit Claude lesen** (Inventur, ab Maurice 0.033): In der Kachel Inventur „🏷 Etikett mit Claude lesen“ antippen und das
  Etikett eines Gefäßes fotografieren. Das Handy verkleinert das Foto auf höchstens 1568 px. Claude liest über den ScienceHub-Vermittler
  Name, Hersteller, Artikelnummer, CAS, Charge, Verfall und Füllmenge und gibt sie als festes Schema zurück. Matucana zeigt einen
  Vorschlag: alle Felder sind änderbar, unsicher gelesene Felder sind orange markiert, passende Artikel im Bestand (über CAS,
  Artikelnummer und Name) stehen darunter. Erst nach dem Antippen von „＋ Gebinde zu diesem Artikel“ oder „＋ Als neuen Artikel
  anlegen“ wird etwas angelegt, und zwar als „bei der Inventur neu erfasst“ und gezählt. Das Foto wird nicht gespeichert. Der Knopf
  erscheint nur für Bearbeiter/Admins mit Claude-Freischaltung (Benutzerverwaltung → „🤖 Claude …“), die Kosten gehen auf ihr
  Monatsbudget. Ab Maurice 0.034 liest Claude auch Signalwort, Piktogramme (GHS01–GHS09), H- und P-Sätze, Reinheit und Formel. Ein
  neuer Artikel bekommt sie gleich mit; bei einem vorhandenen Artikel werden nur leere Felder ergänzt (Haken, Protokoll in Parodia).
  Maßgeblich bleibt das Sicherheitsdatenblatt.
- **Lieferschein mit Claude lesen** (Wareneingang, ab Maurice 0.034): „📄 Lieferschein mit Claude lesen“ antippen und den Lieferschein
  fotografieren, weitere Seiten mit „📷 Weitere Seite“. Claude liest Lieferant, Lieferscheinnummer und alle Positionen (Artikelnummer,
  Bezeichnung, Anzahl, Inhalt je Gebinde, Charge, Verfall). Matucana ordnet jede Position einer bestellten oder offenen Position der
  Bestellliste bzw. einer vergangenen Bestellung zu (Artikelnummer, sonst Bezeichnung). Gebucht wird erst nach „✓ Angehakte Positionen
  buchen“ und nur, was angehakt ist; die Lieferscheinnummer steht danach an den Gebinden. Positionen ohne Bestellung bucht man wie
  bisher einzeln.
- **Budget-Hinweis:** Ab 80 % des Claude-Monatsbudgets zeigt Matucana nach dem Lesen einen Hinweis mit dem Rest.
- **Nachvollziehbar (ab Maurice 0.035):** Was mit Claude gelesen und danach angelegt oder gebucht wurde, steht im Protokoll von Parodia
  mit „(Claude)“. Im Claude-Connector zeigt `claude_aenderungen` diese Einträge mit der Quelle „Matucana (Claude-API)“.
- **Assistent** (Kachel „🤖 Assistent“, ab Maurice 0.036): Fragen in eigenen Worten eintippen oder mit 🎤 sprechen, z. B. „Wie viel
  Methanol ist noch da?“, „Wo steht Probe 41?“, „Ist das HPLC morgen frei?“. Claude liest dazu über den Vermittler nur die Funktionen
  dieser App (Artikel, Gebinde, Proben, Gerätebuchungen, was leer ist). Verbrauch melden, Lagerort setzen und eine abgeleitete Probe
  anlegen (z. B. Extrakt aus Probe 41) schlägt Claude nur vor: Matucana zeigt eine Karte mit den gelesenen Angaben, ausgeführt wird
  erst nach „✓ Ausführen“. Solche Änderungen tragen „(Claude)“ (Bemerkung, Verlauf, Protokoll „(Matucana) (Claude)“) und erscheinen in
  `claude_aenderungen` des Connectors unter „Matucana (Claude-API)“. Nur mit Claude-Freischaltung, Kosten auf das eigene Budget.
  Die Spracheingabe nutzt die Spracherkennung des Browsers; Chrome schickt die Aufnahme dafür an Google. Wer das nicht möchte, tippt.
- **Laborjournal** (Kachel „📓 Laborjournal“, ab Maurice 0.037): eine Seite des Papier-Laborbuchs fotografieren, weitere Seiten mit
  „📷 Weitere Seite“. Claude liest die Einträge (Einwaage, Extraktion, Fraktion, Säule, Messung, Beobachtung) wortgetreu und nennt die
  Probe, wie sie notiert ist. Matucana schlägt je Eintrag eine passende Probe vor; man kann eine andere suchen und den Text ändern.
  Gespeichert wird nur Angehaktes und erst nach „✓ Angehakte übernehmen“: als Eintrag im Verlauf der Probe (Einwaage → Entnahme,
  Extraktion, Messung, sonst Notiz; mit „(Laborjournal) (Matucana) (Claude)“) und – wenn angehakt – als neue Probe aus der gewählten
  Ausgangsprobe. Das Foto wird nicht gespeichert. Nur mit Claude-Freischaltung.

**Anmeldung:** dienstliche E-Mail-Adresse (Benutzerverwaltung) und ScienceHub-Passwort. Das Konto entsteht still bei der Anmeldung
in Echinopsis (ab Service Pack 1 zu Melchor Múzquiz), sobald die Adresse eingetragen ist.

**Sicherheit:** Angemeldete Handys dürfen nur die Funktionen im Schema `matucana` aufrufen, keine Tabelle lesen. Jede Funktion
prüft das ScienceHub-Konto (aktiv, nicht „nur lesen“) und trägt die Person in Bewegungen bzw. Protokoll ein.

## Einrichten (Admin)
1. `py werkzeuge\matucana_einrichten.py "<databases-Ordner auf T:>"` – legt das Schema `matucana` an (ändert keine Daten).
2. Supabase-Dashboard → Project Settings → Data API → **Exposed schemas**: `matucana` ergänzen.
3. In `konfig.json` den Publishable key eintragen (derselbe wie in `speicher.json`).
4. Die Dateien dieses Ordners (`index.html`, `konfig.json`, `manifest.webmanifest`, `icon.png`) auf einen Webserver mit HTTPS legen
   (z. B. GitHub Pages oder Webspace der CAU).

5. Für „Etikett mit Claude lesen“ und „Lieferschein mit Claude lesen“ (ab Maurice 0.033 bzw. 0.034):
   - Den Claude-Vermittler einrichten (`supabase/functions/claude-vermittler/LIESMICH.md`), ab Version 0.004.
   - Dort zusätzlich das Secret `CLAUDE_CORS_ORIGINS` auf die Adresse setzen, unter der Matucana liegt, z. B.
     `https://<konto>.github.io` (nur Schema und Host, mehrere durch Kommas getrennt). Danach den Vermittler neu veröffentlichen.
   - Schritt 1 erneut ausführen (0.033: `matucana.claude_ticket`; 0.034: Einstufung und Lieferschein – ergänzt dabei die Spalten
     der Einstufung an `parodia.artikel`, falls sie fehlen).
   - Für den Assistenten (ab Maurice 0.036) Schritt 1 erneut ausführen und `claude_connector_einrichten` (Connector 0.011).
   - Für das Laborjournal (ab Maurice 0.037) Schritt 1 erneut ausführen (`matucana.probe_notiz`).

## Testen ohne Supabase
`py tests\matucana_test.py --server` startet eine nachgebaute Schnittstelle mit lokalem Testserver auf http://127.0.0.1:8781
(Anmeldung `thomas@test.invalid` / `kaktus`).
`py tests\matucana_etikett_test.py` und `py tests\matucana_lieferschein_test.py` prüfen „Etikett mit Claude lesen“ und „Lieferschein
mit Claude lesen“ mit nachgestelltem Vermittler (Claude wird nicht aufgerufen).
`py tests\matucana_assistent_test.py` prüft den Assistenten (Server-Teil und Gespräch mit nachgestelltem Vermittler).
`py tests\matucana_journal_test.py` prüft das Laborjournal (Server-Teil und Ablauf mit nachgestelltem Vermittler).
