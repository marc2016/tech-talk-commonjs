# CLAUDE.md – Tech-Talk „CommonJS unterm Weihnachtsbaum“

Kontext für alle, die an diesem Repo weiterarbeiten (Menschen und Claude).

## Worum es geht

- **Vortrag:** „CommonJS unterm Weihnachtsbaum – von 70 globalen Skripten zu ordentlich verpackten Modulen“
- **Referent:** Marc Lammers
- **Termin:** 11. Dezember 2026, ca. 30 Minuten
- **Publikum:** internes Entwickler-Team mit **gemischten Vorkenntnissen**
- **Anlass:** Unser System läuft auf der **Rhino Engine 1.7** und besteht aus rund **70 JavaScript-Dateien**, deren Funktionen alle **global** verfügbar sind. Ziel ist der schrittweise Umstieg auf **CommonJS-Module** (Rhino bringt `require` seit 1.7R3 mit).
- **Form:** keine klassischen Folien, sondern eine **interaktive, weihnachtliche Web-App** (eine einzige `index.html`, keine Abhängigkeiten).

## Dateien

| Datei | Inhalt |
|---|---|
| `index.html` | Die komplette App: Folien, CSS, SVG-Figuren, Skripte |
| `README.md` | Kurzbeschreibung, Start, Bedienung |
| `assets/CommonJS-Teaser.png` | Teaser-Grafik 2400 × 1260 (z. B. für Einladung/Teams) |
| `assets/teaser.html` | Vorlage, aus der der Teaser per Headless-Chrome gerendert wird |
| `.github/workflows/pages.yml` | Veröffentlicht `index.html` + `assets/` bei jedem Push auf `main` auf GitHub Pages (vorher JS-Syntaxprüfung) |

Veröffentlicht ist die App außerdem als Claude-Artifact „CommonJS unterm Weihnachtsbaum“. Außerdem läuft sie auf GitHub Pages unter https://marc2016.github.io/tech-talk-commonjs/ (automatisch per Actions bei jedem Push auf `main`). Änderungen deshalb immer auf `main` bringen **und** das Artifact neu veröffentlichen.

## Bedienung

- **← / →**, Leertaste, Bild auf/ab: blättern · **Pos1 / Ende**: erste/letzte Folie
- **N** oder Button „Notizen“: Sprechernotizen ein-/ausblenden (Text steht in `data-notes` der jeweiligen `<section>`)
- **P** oder Button „❚❚ Animationen“: Hintergrund-Animationen (Schnee, Schweben, Stern, Kerzenflackern) pausieren/fortsetzen; Zustand wird im Browser gemerkt (`localStorage`), Demo-Animationen laufen weiter. Bei `prefers-reduced-motion` ausgeblendet
- **F** oder Button „Vollbild“: Vollbild ein/aus (Button nur ab 600 px Breite und nur, wenn der Browser Vollbild erlaubt)
- Folien sind eine horizontale Scroll-Snap-Strecke; Punkte unten springen direkt zu einer Folie.

## Folienübersicht (Stand: 11. Dezember 2026)

Marke = Schwierigkeitsplakette oben auf der Folie (`data-lvl`): **alle** = „Für alle“, **mittel** = „Mit Vorwissen“, **profi** = „Deep Dive“.

| # | Marke | Titel | Inhalt / Interaktion |
|---|---|---|---|
| 1 | – | CommonJS unterm Weihnachtsbaum | Titel, Tannenbaum mit Modul-Kugeln, Name + Datum |
| 2 | alle | Drei Wichtel, drei Skripte | **Schrittweise:** Wichtel laufen einzeln herein (→ / Leertaste / Button), erst nach dem dritten blättert → weiter; beim Zurückblättern sind alle sichtbar. Vorstellung vor der Werkbank: Anna (`anna.js`: `geschenk = 'Teddy'`, `verpacken()`), Ben (`ben.js`: `geschenk = 'Fahrrad'`), Cara (`cara.js`: eigenes `verpacken()`) – je Figur, Code, ein Satz; jedes Skript für sich harmlos, Auflösung auf der nächsten Folie |
| 3 | alle | Alle Wichtel, eine Werkbank | **Interaktiv:** Anna, Ben, Cara laufen in Ladereihenfolge zur Werkbank und stapeln Geschenke (`geschenk`, `verpacken()`); darunter `start.js` Zeile für Zeile mit Kommentar, was überdeckt wird, und Annas Ergebnis samt Grund. Start-Reihenfolge **Ben, Cara, Anna** – beim ersten Abspielen klappt es („Glück gehabt“), weil Anna zuletzt lädt. „Wichtel umsortieren“ mischt; aus einer funktionierenden Reihenfolge wird immer eine kaputte. Beim Betreten von vorne wieder Start-Reihenfolge. |
| 4 | alle | Was heute weh tut | Ist-Stand: 6 Probleme der globalen Skripte (Überschreiben, versteckte Abhängigkeiten, Reihenfolge, alles öffentlich, schwer testbar, riskante Änderungen) |
| 5 | alle | Was ist CommonJS? | Definition in einem Satz, drei Werkstätten mit `require`-Pfeilen, kurzer Herkunfts-Zeitstrahl |
| 6 | alle | Vier Begriffe: Werkstatt trifft Code | Scope, global, Modul, Cache – je Bild, Vergleich, Code, Bedeutung |
| 7 | alle | Drei Zutaten, mehr nicht | `require()`, `module.exports`, `exports` – je Bild, Code, Bedeutung |
| 8 | alle | Innen privat, außen verpackt | Modul vs. Aufrufer im Code, privater Zähler |
| 9 | alle | Jedes Modul nur einmal gebaut | **Live-Demo:** `bescherung.js` und `werkstatt.js` fordern Module an. Buttons = Zeilen der Datei, untereinander mit Zeilennummer, pro Datei nur in Reihenfolge klickbar (nächste Zeile gold, erledigte grün ✓, der Aufruf in Zeile 3 beliebig oft); „Von vorn (Sack leeren)“ setzt alles zurück; Log zeigt eingerückt, wer was anfordert und ob gebaut oder aus dem Sack (Cache) geholt wird; Karten im Sack zeigen „1× gebaut“ und „geholt von …“; gemeinsamer Kilometerzähler = dieselbe Instanz |
| 10 | mittel | Module ohne Zustand – nur Funktionen exportieren | Gut (zustandslose Funktion) / Vorsicht (`var km` auf Modulebene) / Fabrik bei Bedarf |
| 11 | mittel | Wo sucht require? | Relativ (`./rentier` → neben der Datei) vs. top-level (`werkzeug/kleber` → ab Modulordner); in Rhino keine `node_modules`-Suche |
| 12 | profi | Zyklen liefern halbe Geschenke | Rentier ↔ Schlitten, halb gefülltes `exports`; Lösung auf der nächsten Folie |
| 13 | profi | Gemeinsames in ein drittes Modul | Lösung zu Folie 12: Rentier und Schlitten holen beide per `require` das neue `geschirr.js`, der frühere Kreis ist durchgestrichen; darunter Code der drei Dateien. Notlösung (`require` erst in der Funktion) nur in den Notizen |
| 14 | mittel | Von unten nach oben schmücken | **Interaktiv:** Abhängigkeitsbaum selbst schmücken. Kugel = Datei; Klick macht sie zum Modul, aber nur wenn alle Abhängigkeiten schon Module sind (sonst wackeln + rote Linien). Dateien: `antrag` → `valid`, `mail`; `valid` → `datum`, `log`; `mail` → `text`, `zahl` (Beispielnamen) |
| 15 | alle | Vier Kerzen bis zur Bescherung | **Interaktiv:** Migrationsplan, pro Klick eine Kerze mit Erklärung: Modulordner klären → Neues nur als Modul → alte Dateien überbrücken → Aufrufer umstellen |
| 16 | mittel | Alt und neu, nebeneinander | Brücken-Muster: `module.exports` + übergangsweise globaler Name. Darunter drei Code-Spalten passend zum Bild: alt `antrag.js` (ruft global auf), `datum.js` (Modul + Brücke), neu `mail.js` (per `require`). Notiz: Brücke entsteht erst beim Laden – `load` in der Startreihenfolge durch `require` ersetzen |
| 17 | alle | Was uns CommonJS bringt | Abschluss: 8 Vorteile als Bildkacheln (Gegenstück zu Folie 4) |
| 18 | – | Frohe Weihnachten – und Fragen? | Nur Bild, Titel, Buttons (bewusst keine Zusammenfassung) |
| 19 | – | Wichtel-Prüfung zwischen den Jahren | **Optionales** Bonus-Quiz (5 Fragen) „gegen Feiertags-Langeweile“, nicht Teil der 30 Minuten |

## Inhaltliche Leitlinien

- **Wenig Text, viele Bilder.** Pro Folie: Überschrift, höchstens ein kurzer Satz, ein großes Bild. Erklärungen gehören in die **Sprechernotizen**.
- **Technik nicht zu kurz kommen lassen:** Werkstatt-Vergleich immer mit echtem Code-Bezug kombinieren (Bild → Vergleich → Code → Bedeutung).
- **Gemischtes Publikum:** Schwierigkeitsplaketten nutzen; die Kernaussage steht immer in der großen Zeile.
- **Bewusst entfernt** (nicht wieder einbauen, außer auf Wunsch): Folie „CommonJS in Rhino einschalten“ (Java-Setup), Folie „Ein require in 12 Zeilen“, Zusammenfassung auf der Schlussfolie, Ratefolie „Welches Geschenk kommt leer an?“ (die `exports`-Falle steht jetzt auf der Kachel in „Drei Zutaten“), Folie „CommonJS oder ES Modules?“.
- **Kernbotschaften:** eigener Scope statt Werkbank; `require` liefert immer `module.exports`; ein Modul ist pro Cache ein Singleton → **Module ohne Zustand schreiben, nur Funktionen exportieren**; Migration Datei für Datei mit Brücke, von den Blättern zur Spitze.
- **Code-Beispiele Rhino-1.7-tauglich halten:** `var` und `function`, **keine Pfeilfunktionen**, kein `let`/`const`, kein `import`.
- **Platzhalter**, die an das echte System angepasst werden müssen: `[modulordner]`, `[globalesObjekt]`. Dateinamen wie `datum.js`, `antrag.js`, `valid.js` sind Beispiele.

## Gestaltung

- **Motiv:** Wichtel-Werkstatt am Nordpol. global = Werkbank für alle, Modul = Werkstatt mit Tür, Export = Geschenk, `require` = Wunschzettel, Cache = Sack des Weihnachtsmanns.
- **Farben** (CSS-Variablen in `:root`): Tannengrün-Nacht `--bg #0f2e24`, Karten `--card #1c4a3a`, Linien `--line #2c6350`, Schnee `--ink #f4f6f0`, gedämpft `--soft #c3d6cb`, Beerenrot `--red #e0364f`, Kerzengold `--gold #f3c45a`, Code `--code #0a1f18`. Einheitlich dunkles Theme.
- **Schriften** (Google Fonts): Fredoka (Überschriften), Nunito (Text), JetBrains Mono (Code).
- **Wiederverwendbare SVG-Figuren** als `<symbol>` am Anfang von `<body>`: `gift` (rot), `gift2` (blau), `gift3` (gold), `elf`, `sack`, `list` (Wunschzettel), `house` (Werkstatt), `bench` (Werkbank), `deer` (Rentier), `sleigh` (Schlitten). Einbinden mit `<use href="#gift" …>`.
- **Geschenkfarben der Wichtel** (Folie 2 und Werkbank): Anna = `gift` (rot), Ben = `gift2` (blau), Cara = `gift3` (gold).
- **SVG-IDs eindeutig halten** (z. B. Pfeilspitzen-Marker `ah3`…`ah6`): doppelte IDs greifen sonst auf den falschen Marker.
- **Achtung IDs:** keine HTML-Elemente mit denselben IDs wie die Symbole anlegen (z. B. kein `id="sack"` oder `id="bench"`), sonst greift `<use>` auf das falsche Element.
- Snowfall-Canvas im Hintergrund; `prefers-reduced-motion` schaltet Animationen ab. Neue Dauer-Animationen in die Pausen-Regel `html.still …{animation-play-state:paused}` aufnehmen.
- Handy (≤ 600 px): Folienpunkte in eigener Zeile über den Buttons, Vollbild-Button ausgeblendet.
- Deutsche Typografie: „…“ und ’ in Texten; im Code gerade Anführungszeichen.

## Technik

- Eine Datei, kein Build. Jede Folie: `<section class="slide" data-lvl="…" data-notes="…">` mit `<div class="in">`, davor optional ein eigener `<style>`-Block.
- Ein einziges `<script>` am Ende: Navigation, Notizen, Plaketten, Schnee, dann je ein Block pro interaktiver Folie (Drei Wichtel, Werkbank, Mini-CommonJS, Baum, Kerzen, Quiz).
- Schritte innerhalb einer Folie: `nextHooks.set(folie, fn)` – `fn` gibt `true` zurück, solange sie → selbst verbraucht; `enterHooks.set(folie, fn(von, nach))` setzt den Zustand beim Betreten.
- Externe Werte immer über `textContent` bzw. die Funktion `esc()` ausgeben.

## Prüfen vor dem Commit

1. JavaScript syntaktisch prüfen:
   `node -e "const s=require('fs').readFileSync('index.html','utf8');new Function(s.match(/<script>([\s\S]*)<\/script>/)[1])"`
2. Mit Playwright + Chrome (`/usr/bin/google-chrome`) Screenshots bei **1440 × 900** (Laptop/Beamer) und **390 × 844** (Handy) machen, interaktive Folien durchklicken und auf `pageerror` achten.
3. Danach committen, pushen und das Artifact neu veröffentlichen.

## Commits

- Commit-Nachrichten auf Deutsch, kurz und beschreibend.
- Branch: `main`.

## Offene Punkte

- Bonus-Quiz ausbauen (Idee: mehr Fragen, Erklärung nach jeder Antwort, Code-Rätsel, Schwierigkeitsstufen) – noch nicht entschieden.
- Teaser-Grafik ohne Name und Datum – bei Bedarf in `assets/teaser.html` ergänzen und neu rendern.
