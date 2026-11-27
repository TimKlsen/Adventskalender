# 🎄 Digitaler Adventskalender 2026

Ein weihnachtlicher Adventskalender für das Handy – eine einzige Datei, kein Build, keine Abhängigkeiten.

## ✨ Funktionen

- **Countdown bis zum 01.12.2026**, danach startet der Kalender automatisch
- **24 Törchen** – jeden Tag lässt sich das aktuelle Törchen öffnen (verpasste Tage bleiben nachholbar, künftige sind gesperrt)
- Hinter jedem Törchen: ein **Motivationsspruch** oder ein **Weihnachtsgedicht**
- **„Dein Zusatz"**: Ein Tipp auf das 🎁 verrät das Geschenk
- **Countdown zum nächsten Törchen**, direkt unter dem Inhalt
- Winterlicher, warmer Look mit leise fallendem Schnee
- Geöffnete Törchen und Geschenke werden im Browser gespeichert

## 🎁 Zusätze

| Zusatz | Anzahl |
|---|---|
| Kinder Cards | 5× |
| 3 Lotus Kekse | 4× |
| Weiße Duplo | 10× |
| Kein Zusatz | 3 Tage |
| ❓ Sonderaktion | am 6. und 24. Dezember |

Die Verteilung auf die Tage wirkt zufällig, ist aber über einen festen Seed (`2026`) fest vorgegeben. Jeder sieht dadurch dasselbe, und Neuladen oder Löschen des Browserspeichers ändert nichts.

## 🚀 Auf GitHub Pages veröffentlichen

1. Neues Repository auf GitHub anlegen, z. B. `adventskalender`
2. `index.html` und `README.md` hochladen (**Add file → Upload files**)
3. **Settings → Pages**: Bei *Branch* `main` und `/ (root)` auswählen, speichern
4. Nach 1–2 Minuten ist der Kalender erreichbar unter:
   `https://DEIN-NAME.github.io/adventskalender/`

Den Link kann man auf dem Handy zum Startbildschirm hinzufügen, dann fühlt er sich wie eine App an.

## 🧪 Testen

Nur vor dem 1. Dezember 2026 (danach ist der Testmodus automatisch gesperrt) lässt sich ein beliebiger Tag simulieren, indem man einen Parameter an die Adresse hängt:

| Adresse | Wirkung |
|---|---|
| `…/?tag=5` | Simuliert den 5. Dezember |
| `…/?tag=24` | Simuliert Heiligabend |
| `…/?tag=5&reset=1` | Simuliert den Tag und löscht den gespeicherten Fortschritt |

> ⚠️ Mit dem Testparameter lassen sich alle Tage und Zusätze vorab ansehen. Wer den Kalender verschenkt, sollte den Trick nicht verraten.

## ✏️ Anpassen

Alles Wichtige steht oben im Skript in `index.html`:

- **`TEXTE`** – die 24 Sprüche und Gedichte (Position 1 = Törchen 1)
- **`GESCHENKE`** – Art und Anzahl der Zusätze
- **`SPECIAL`** – Tage mit Sonderaktion (❓)
- **Tage ohne Zusatz** – ergeben sich aus der Zahl der Geschenke (24 Tage − Sondertage − Geschenke)
- **Seed** – `rng(2026)` ändern, um eine andere Verteilung der Zusätze zu erhalten
- **Farben** – im `<style>`-Bereich, z. B. `body`, `.door`, `.btn`

Wenn du Anzahl oder Art der Geschenke änderst, passe die Zahl der „none"-Einträge im Pool an, damit insgesamt 22 Einträge (24 Tage minus 2 Sondertage) herauskommen.

## 📝 Hinweise

- Die Uhrzeit stammt vom Gerät. Ein Törchen öffnet sich um 00:00 Uhr Ortszeit.
- Der Fortschritt liegt im `localStorage` des jeweiligen Browsers. Ein anderes Gerät oder ein gelöschter Browserspeicher beginnt von vorn, die Zusätze bleiben aber dieselben.
- Die Gedichte sind selbst geschrieben.

Frohe Adventszeit! 🕯️
