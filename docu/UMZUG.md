# Umzug nach https://martin1088.github.io/

**Erledigt am 12.12.2026.** Die Seite ist von `https://martin1088.github.io/journey/`
in das Hauptverzeichnis `https://martin1088.github.io/` gezogen. Der Build erkennt am
Pages-Pfad selbst, ob er unter einem Unterpfad oder im Hauptverzeichnis läuft.

## Aufteilung der Repositories

GitHub vergibt Adressen nach dem Repository-Namen:

| Repository                      | Zweck                                         |
|---------------------------------|-----------------------------------------------|
| `Martin1088/Martin1088.github.io` | diese Website, im Hauptverzeichnis           |
| `Martin1088/martin1088`         | nur das Profil-README (kein Pages)            |
| `Martin1088/journey`            | alte Website, Pages aus, archiviert           |

Die englischen Seiten liegen weiter unter `/journey/…` (zum Beispiel `/journey/dkfz/`).
Ein Repository `journey` mit eigener Pages-Seite würde genau diese Adressen verdecken –
deshalb ist Pages dort abgeschaltet.

## Was gemacht wurde

1. Repository `martin1088` (Website-Code) in `Martin1088.github.io` umbenannt:
   `gh repo rename Martin1088.github.io --yes`
2. Pages im alten Repository `journey` abgeschaltet und archiviert:
   `gh api -X DELETE repos/Martin1088/journey/pages`, `gh repo archive Martin1088/journey --yes`
3. Pages-Quelle „GitHub Actions“ geprüft, Workflow neu gestartet:
   `gh workflow run pages.yml --ref main -R Martin1088/Martin1088.github.io`
   (wichtig: erst der neue Build setzt Base-Href, Canonical-Links, Sitemap und `robots.txt` auf die Wurzel).
4. Neues Repository `Martin1088/martin1088` nur mit dem Profil-README angelegt.
5. Getestet: `/`, `/de/`, `/coaching/`, `/journey/`, `/sitemap.xml`, `/robots.txt` liefern 200,
   Canonical ist `https://martin1088.github.io/`, `/journey/de/weg/dkfz/` leitet auf `/de/weg/dkfz/` weiter.

Die frühere Adresse `https://martin1088.github.io/martin1088/` gibt es nicht mehr (404).

### Alte Adressen

| Alt (bis Dezember 2026)                       | Neu                         |
|-----------------------------------------------|-----------------------------|
| `/journey/de/…`                               | `/de/…`                     |
| `/journey/coaching/`, `/journey/search/`      | `/coaching/`, `/search/`    |
| `/journey/journey/…` (englische Kapitel)      | `/journey/…`                |
| `/journey/` (alte englische Startseite)       | bleibt: englische Übersicht „Journey“ |

Weiterleitungsseiten tragen `noindex` und einen Canonical-Link auf die neue Adresse,
damit Google nur die neuen Adressen aufnimmt.

## Google Search Console

1. https://search.google.com/search-console → Property hinzufügen →
   **URL-Präfix** `https://martin1088.github.io/`.
2. Bestätigen mit **HTML-Datei**: die Datei (z. B. `google1234abcd.html`) in den Ordner
   `journey-app/public/` legen (Ordner neu anlegen), committen, pushen, nach dem Deploy
   „Bestätigen“ klicken. Alles in `public/` landet unverändert im Hauptverzeichnis.
3. Sitemaps → `sitemap.xml` einreichen.
4. URL-Prüfung → `https://martin1088.github.io/` und `https://martin1088.github.io/de/`
   → „Indexierung beantragen“.
5. Strukturierte Daten prüfen: https://search.google.com/test/rich-results mit der Startseite.

## Links nachziehen

- GitHub-Profil → Edit profile → Website: `https://martin1088.github.io/`
- LinkedIn
- READMEs der Tutorial-Repositories (Rust-, Java-, Python-, PlantUML-With-Screenreader …)

## Später: eigene Domain (z. B. martinjurk.de)

Jederzeit möglich, ohne Code-Änderung:

1. Domain kaufen (ca. 5–15 € im Jahr).
2. DNS: `A`-Records auf `185.199.108.153`, `185.199.109.153`, `185.199.110.153`,
   `185.199.111.153`; `CNAME` für `www` auf `martin1088.github.io`.
3. Settings → Pages → Custom domain: `martinjurk.de`, danach „Enforce HTTPS“.
4. Workflow neu starten – Canonical-Links, Sitemap und `robots.txt` folgen automatisch.
5. Search Console: neue Property für die Domain anlegen und Sitemap dort einreichen.

GitHub leitet `martin1088.github.io` dann dauerhaft (301) auf die Domain weiter,
Google übernimmt die Bewertung der alten Adressen.
