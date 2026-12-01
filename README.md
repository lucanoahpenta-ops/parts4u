# Parts 4 U

Setup-Finder, Teile-Katalog und Tuning-Hilfe für 2-Takt-Roller (Minarelli horizontal/vertikal, Piaggio Hi-Per2, Peugeot).

Die Seite ist eine einzelne Datei (`index.html`) ohne Build-Schritt und ohne externe Dienste.

## Online stellen mit GitHub Pages

1. Neues Repository auf github.com anlegen (z. B. `parts4u`).
2. „Add file → Upload files“, den Inhalt dieses Ordners hineinziehen (`index.html`, `scripts/`, `.nojekyll`, `README.md`) und „Commit changes“ drücken.
3. „Settings → Pages → Build and deployment“: Source „Deploy from a branch“, Branch `main`, Ordner `/ (root)`, speichern.
4. Nach ein bis zwei Minuten ist die Seite erreichbar unter `https://<dein-name>.github.io/parts4u/`.

## Echte Scooter-Attack-Artikel importieren

```
pip install requests beautifulsoup4 lxml playwright && playwright install chromium
python scripts/scrape_scooter_attack.py --categories cats.txt --browser --out catalog.json
```

`cats.txt` enthält pro Zeile eine Kategorie-URL (Zylinder, Auspuff, Vergaser). Danach `catalog.json` oben auf der Seite über „catalog.json importieren“ laden. Die Datei bleibt nur im Browser gespeichert und wird nicht ins Repository gelegt.

## Hinweise

- Das Repository ist öffentlich sichtbar, wenn du es nicht als privat anlegst (GitHub Pages für private Repositories braucht je nach Tarif ein bezahltes Konto).
- Kosten sind Schätzspannen, PS- und km/h-Werte Modellschätzungen ohne Prüfstandsgarantie.
- Vor dem Veröffentlichen gescrapter Daten die AGB von scooter-attack.com prüfen.
