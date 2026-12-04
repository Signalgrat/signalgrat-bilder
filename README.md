# signalgrat-bilder

Bilderablage (`kw50/` …) und die Web-App **Story-Rangliste**.

---

## Story-Rangliste – die besten Videospielgeschichten 2011–2026

Statische Web-App (ohne Backend) im Ordner [`story-rangliste/`](story-rangliste/).
Live: `https://signalgrat.github.io/signalgrat-bilder/story-rangliste/` (nach Einrichtung, siehe unten)

| Datei | Zweck |
|---|---|
| `story-rangliste/index.html`, `app.js`, `style.css` | App |
| `story-rangliste/games.json` | Startliste (`"liste": "start"`) + Reserve-Pool (`"liste": "reserve"`) |
| `story-rangliste/pruefliste.md` | Ergebnis des letzten RAWG-Abgleichs |
| `tools/rawg-sync.mjs` | RAWG-Abgleich (Covers, Jahr, Plattformen) |
| `.github/workflows/rawg-sync.yml` | Workflow „RAWG-Abgleich“ (manuell) |
| `.github/workflows/pages.yml` | Deployment auf GitHub Pages |

### Einmalige Einrichtung

1. **API-Key hinterlegen:** Settings → Secrets and variables → Actions → *New repository secret*
   Name: `RAWG_API_KEY`, Wert: Key von https://rawg.io/apidocs. Der Key steht nie im Code.
2. **Pages aktivieren:** Settings → Pages → Source: **GitHub Actions**.
3. Änderungen auf `main` bringen → der Workflow „GitHub Pages Deployment“ läuft automatisch.

### Workflow starten (RAWG-Abgleich)

1. Tab **Actions** → **RAWG-Abgleich (Covers & Prüfliste)** → **Run workflow**.
2. Branch `main` wählen. Option *Nur Titel ohne RAWG-ID* aktivieren, wenn nur neue Pool-Titel abgeglichen werden sollen.
3. Das Skript schreibt `rawgId`, `rawgSlug` und `cover` in `games.json`, committet automatisch und startet danach das Deployment.

Angaben in der Liste (Jahr, Plattformen) werden **nie** überschrieben. Abweichungen landen im Feld `pruefen` (Präfix `RAWG:`) und erscheinen in der App als „(prüfen)“.

### Prüfliste ansehen

- Im Workflow-Lauf: **Summary** (Abschnitte: Nicht gefunden · Unsichere Zuordnungen · Abweichung Jahr · Abweichung Plattformen · Manuelle Hinweise).
- Oder die Datei [`story-rangliste/pruefliste.md`](story-rangliste/pruefliste.md) im Repo.

Korrigieren:
- **Falsche Zuordnung** (z. B. Original statt Remake): beim Spiel `"rawgSlugFix": "<slug-von-rawg.io>"` eintragen (Slug = letzter Teil der RAWG-URL) und Workflow erneut starten.
- **Falsches Jahr/Plattform in der Liste:** in `games.json` korrigieren, danach Workflow erneut starten (die `RAWG:`-Hinweise werden neu berechnet).
- Manuelle Hinweise (ohne `RAWG:`-Präfix) bleiben erhalten, bis du sie selbst löschst.

### Pool erweitern

Neuen Eintrag in `games.json` am Ende ergänzen (Reihenfolge der Reserve = Reihenfolge bei „+10 Titel“):

```json
{
  "id": "eindeutige-id",
  "liste": "reserve",
  "title": "Offizieller Titel (englisch, wie bei RAWG)",
  "year": 2024,
  "platforms": ["PC", "PS5", "Xbox Series X|S"],
  "genre": "Action-Adventure",
  "hours": 15,
  "story": "1–2 Sätze ohne Spoiler.",
  "pruefen": [],
  "rawgId": null,
  "rawgSlug": null,
  "cover": null
}
```

Regeln: Jahr 2011–2026 · nur Plattformen `PC`, `Xbox Series X|S`, `Xbox One`, `PS4`, `PS5`, `Nintendo Switch`, `Nintendo Switch 2`, `Meta Quest 3` · kein Horror (Ausnahme: Story-Spiele mit einzelnen Horror-Elementen) · kein Duplikat (Ports/Definitive/GOTY = gleicher Eintrag; Remake/Remaster darf eigener Eintrag sein, dann `"typ": "remake"` bzw. `"remaster"` setzen). Unsichere Angaben als Text in `pruefen` vermerken.
Optional: `"hinweis"` (Zusatzinfo in der Detailansicht).

Danach Workflow mit *Nur Titel ohne RAWG-ID* starten. Bestehende Nutzerdaten (localStorage) bleiben erhalten; neue Titel erscheinen über „+10 Titel“.

### Lokal testen

```bash
cd story-rangliste && python3 -m http.server 8000   # dann http://localhost:8000
```
(Direktes Öffnen per Doppelklick funktioniert nicht, da `games.json` per fetch geladen wird.)
