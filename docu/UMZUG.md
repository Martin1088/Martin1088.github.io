# Google Search Console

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
