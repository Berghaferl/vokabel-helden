# Vokabel-Helden

Vokabeltrainer für das Englischbuch „English G Headlight 1“ (Cornelsen). Läuft im Browser, keine Installation, kein Server nötig.
Vorinstalliert ist Seite 190 („Nice to meet you!“, 39 Einträge).

## Dateien

| Datei | Wofür |
|---|---|
| `index.html` | die ganze App |
| `manifest.webmanifest`, `sw.js`, `*.png` | Symbol auf dem Home-Bildschirm und Offline-Betrieb |
| `seite-190.txt` | Beispiel für das Import-Format |
| `server/`, `ANLEITUNG-Synology.md` | optional: Sync-Dienst für die Synology (Docker) und Einrichtungs-Anleitung |

## Veröffentlichen – Variante A: GitHub Pages (am einfachsten)

1. Auf github.com ein neues Repository anlegen, z. B. `vokabel-helden` (muss für das kostenlose GitHub Pages **öffentlich** sein; es stehen nur Vokabeln darin, der Lernstand bleibt auf dem Gerät).
2. „Add file → Upload files“ und **alle** Dateien aus diesem Ordner hochladen (entpackt, nicht als ZIP).
3. Settings → Pages → Source: „Deploy from a branch“, Branch `main`, Ordner `/ (root)`. Nach ein bis zwei Minuten steht die Adresse da: `https://<dein-name>.github.io/vokabel-helden/`
4. Adresse auf dem iPad in **Safari** öffnen.

## Variante B: Synology

1. Web Station installieren, einen statischen Webserver anlegen, Ordner z. B. `web/vokabel`, und alle Dateien dort hineinkopieren.
2. **Wichtig:** Das Mikrofon (Einsprechen) funktioniert nur über **HTTPS**. Also Reverse Proxy + Zertifikat (z. B. Let's Encrypt über deine Synology-Adresse) einrichten. Ohne HTTPS gehen Vorlesen, Schreiben und Aufdecken, aber nicht das Einsprechen.

## Auf dem iPad / iPhone

- Einsprechen: In den iOS-Einstellungen muss die **Diktierfunktion** an sein (Einstellungen → Allgemein → Tastatur → Diktierfunktion). Beim ersten Mal das Mikrofon erlauben. Die Erkennung läuft über Apple-Server, also mit Internet.
- „Zum Home-Bildschirm“ (Teilen-Symbol in Safari) legt ein App-Symbol an. **Bitte ausprobieren, ob das Einsprechen auch darüber geht.** Wenn nicht, die Seite im Safari öffnen (Lesezeichen) und Schreiben/Aufdecken nutzen, wenn kein Mikro.
- Der Lernstand liegt im Browser des Geräts. Jedes Gerät (iPad, PC, Handy) hat seine eigenen Daten, auch Safari und das Home-Bildschirm-Symbol sind getrennt. Unter „Vokabeln → Sicherung“ kann alles als Datei gesichert und auf einem anderen Gerät wieder geladen werden – ab und zu machen. Auf Wunsch kommt der API-Schlüssel mit in die Sicherung (Datei dann nicht weitergeben).

## Üben

- **Quiz im Querformat:** Frage links, Lösung rechts, die Töpfe stehen groß fest unten. Die Vokabel fliegt von der Karte in den Topf, in dem sie lag, und von dort in den neuen Topf.
- **Belohnung:** Konfetti, Feuerwerk, Emoji-Regen oder Ballons plus wechselnde Sprüche (Einstellungen → Belohnung, auch abschaltbar).
- **Korrigieren mitten in der Aufgabe:** Der kleine ✏️-Knopf oben rechts in der Karte (und „Vokabel korrigieren“ nach dem Prüfen) öffnet direkt das Bearbeiten-Fenster.
- **Zufall (🎲):** Unter „Wie antworten?“ wählt die App pro Vokabel zufällig Sprechen oder Schreiben (nie dreimal dasselbe hintereinander; ohne Spracherkennung nur Schreiben).
- **Tipp-Knopf (💡):** Weiß Edda ein Wort nicht, deckt der Knopf erst den ersten Buchstaben auf, bei jedem weiteren Druck einen mehr (auch im Sprechen-, Schreiben- und Aufdecken-Modus). Wer das Wort damit findet, hat es „mit Tipp“ richtig: Die Vokabel bleibt im Topf (eine neue kommt in Topf 1), zählt nicht als „gleich richtig“ und kommt in der Runde noch einmal. „Lösung zeigen“ zählt als falsch.
- **Beispielsätze (💬):** Nach dem Prüfen liest die App das Wort und danach einen ganz einfachen Satz damit vor; der Knopf „💬 Im Satz“ spielt ihn jederzeit ab. Für Seite 190 sind fertige Sätze eingebaut. Für alle anderen Seiten erzeugt Claude die Sätze (Einstellungen → Beispielsätze → „Fehlende Sätze erzeugen“, braucht den Schlüssel vom Foto-Scan; neue und alte Seiten bekommen sie automatisch im Hintergrund, sobald ein Schlüssel auf dem Gerät eingetragen ist; abschaltbar) oder man trägt sie bei der Vokabel (✏️) von Hand ein. Mitsprechen lässt sich unter Einstellungen ausschalten.
- **Einsprechen genauer:** Zahlen werden bis 999 erkannt („33“ = „thirty-three“ = „dreiunddreißig“). Zählt der Hauptvorschlag der Erkennung nicht, werden die Nebenvorschläge nur noch akzeptiert, wenn sie fast gleich klingen („help“ wird nicht mehr zu „hope“). Kurze Wörter (bis 5 Buchstaben) müssen genau stimmen.
- **Suche / Wörterbuch:** Vokabeln → Suchfeld. Durchsucht alle Seiten (Englisch und Deutsch), mit 🔊 zum Anhören und ✏️ zum Korrigieren.
- **Mehrzahl und Klammern:** „fish, pl fish“ wird als Wort „fish“ gefragt und gesprochen (Mehrzahl nur als Hinweis). Bei „listen (to)“ gelten „listen“ und „listen to“ als richtig. Hinweise wie „(= I am)“ oder „(wörtlich: …)“ müssen nicht gesagt werden.
- **Startseite:** Seiten mit gleicher Überschrift (oder gleicher „Gruppe“, einstellbar unter Vokabeln → Seite → ✏️) sind zuklappbar zusammengefasst. Pro Seite steht, wie viele Vokabeln neu, am Üben oder fertig sind.
- **Synchronisieren (optional):** Einstellungen → Synchronisieren gleicht Vokabeln und Lernstand mit einem eigenen Server ab (Anleitung: `ANLEITUNG-Synology.md`). Ohne Server arbeitet die App wie bisher nur auf dem Gerät.
- **Gezielt aus einem Topf üben:** Meine Töpfe → Topf antippen → 10, 20 oder alle üben.

## Zweite Sprache (Spanisch) und getrennte Vokabeln

- **Sprache:** Einstellungen → „Sprache der Vokabeln“ → Englisch oder Spanisch. Das stellt Aussprache (es-ES), Mikrofon, Prüfung (Akzente egal, ñ zählt, Artikel optional, Zahlen bis 999), Foto-Scan-Auftrag und Beispielsätze um. Beim Schreiben gibt es eine Sonderzeichen-Leiste (ñ á é í ó ú ü ¿ ¡). Beim Tipp-Knopf bleibt der Artikel (el, la …) stehen, geraten wird das Wort.
- **Eigener Bereich auf dem Sync-Server:** Beim Verbinden gibt es das Feld „Bereich“. Leer = der bisherige gemeinsame Bestand (z. B. Edda/Englisch). Mit einem Namen (z. B. `spanisch`) legt der Server eine eigene Datei `data-spanisch.json` an, Vokabeln und Lernstand sind dann komplett getrennt. Die Sprache wird mit synchronisiert: Ein zweites Gerät, das sich mit demselben Bereich verbindet, stellt sich selbst auf Spanisch um.
- **Server aktualisieren:** Dafür braucht der Server die neue `server/server.js` (ältere Versionen kennen keine Bereiche; die App verweigert dann das Verbinden mit Bereich, damit nichts im falschen Bestand landet). Auf der Synology: neue `server.js` in `docker/vokabel-sync/` per File Station überschreiben, dann den Container `vokabel-sync` neu starten. Bestehende Daten (`data/data.json`) bleiben unberührt.

## Neue Seiten hinzufügen (Tochter/Frau können das selbst)

### Mit Foto-Scan (empfohlen)

Einmalig, durch ein Elternteil: Unter **Einstellungen → Foto-Scan** einen Claude-API-Schlüssel eintragen (Anleitung steht dort in der App). Der Schlüssel liegt nur auf diesem Gerät, nicht im Backup und nicht auf GitHub. Beim Scannen wird das Foto zur Erkennung an Anthropic gesendet; eine Seite kostet in der Regel nur wenige Cent.

Danach: **Vokabeln → Neue Seite hinzufügen → 📷 Foto aufnehmen** (oder „Aus Fotos wählen“, auch mehrere Fotos auf einmal). Nach etwa 10–20 Sekunden erscheint eine Vorschau mit dem Foto zum Vergleichen. Stimmt etwas nicht, im Textfeld korrigieren und „Prüfen“ tippen, sonst „Speichern“.
Tipp für gute Ergebnisse: nur die Vokabelspalten, gerade von oben, gut beleuchtet.

### Ohne Foto-Scan (von Hand)

1. In der App: **Vokabeln → Neue Seite hinzufügen**.
2. Foto der Buchseite machen und in Claude (oder ChatGPT/Gemini) hochladen. Dazu den Auftrag schicken, den die App mit einem Tipp auf „Auftrag kopieren“ bereitstellt.
3. Die Antwort in der App einfügen, „Prüfen“ tippen, Vorschau kontrollieren, „Speichern“.

Format pro Zeile: `englisch [Lautschrift] | deutsch`. Mehrere deutsche Bedeutungen mit `;` oder `,` trennen – jede gilt als richtige Antwort.
Eine Zeile `# Seite 191 | Überschrift` am Anfang legt Seitenzahl und Titel fest; so lassen sich auch mehrere Seiten auf einmal einfügen.
Einzelne Vokabeln lassen sich unter „Vokabeln → Seite antippen → ✏️“ korrigieren.

### Lautlos-Modus (iPhone) und Spanisch sprechen
- Einstellungen → „Auch im Lautlos-Modus sprechen“ (standardmäßig an): die App versucht, trotz Lautlos-Schalter zu sprechen.
- Beim Sprechen zählen im Spanischen gleich klingende Schreibweisen als richtig (b/v, ll/y, stummes h, c/z/s, qu/k, g/j). Beim Schreiben gilt weiterhin die genaue Schreibweise.
