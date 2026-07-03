# Holistisches Audit: naturbeobachter.de

**Stand:** 03.07.2026 · **Auditor:** Interdisziplinäres 10-Rollen-Audit-Team (Claude Code)
**Methodik:** 45 spezialisierte Analyse-Agenten in 10 Fachrollen, jeder kritische/hohe Befund adversarial gegengeprüft (34 Verifikationen: 28× bestätigt, 6× plausibel, **0× widerlegt**).
**Datenbasis:** SISTRIX-API (Onpage-Crawl vom 01.07.2026 mit 5.015 Seiten, Rankings, Backlinks, AI-Visibility), DNS-Analysen, Web-Recherche. Direkter HTTP-Zugriff auf die Live-Site war in der Audit-Umgebung durch Netzwerk-Policy blockiert; entsprechend gekennzeichnete Punkte sind Hypothesen. Das GitHub-Repo `bblum79/naturbeobachter-de` war zum Auditzeitpunkt leer — es gab keinen Quellcode zu prüfen (das ist selbst ein Befund, siehe DevOps).

---

## 1. Executive Summary

**Die Lage in einem Satz:** Die Site wurde zwischen dem 24.06. und 01.07.2026 komplett von WordPress auf eine neue Next.js-Portal-App (Render-Hosting) umgestellt — der Relaunch ist technisch beeindruckend ambitioniert, aber **unfertig live gegangen** und macht die Domain in ihrem aktuellen Zustand für Google praktisch unsichtbar, während gleichzeitig eine abmahnfähige Rechtslücke (Datenschutzerklärung = 404) besteht.

**Die gute Nachricht:** Das Rettungsfenster ist offen. Google hat die fehlerhafte Konfiguration noch nicht verarbeitet (die Render-Domain ist noch nicht indexiert, der Index enthält noch die alten WordPress-URLs), die verlorene Medienbibliothek liegt vermutlich noch auf dem aktiven All-Inkl-Konto, und die wichtigsten Fixes sind Konfigurationsänderungen, keine Großprojekte.

### Ampel-Übersicht

| Fachbereich | Ampel | Kernbefund |
|---|---|---|
| 💻 Architektur & Development | 🔴 | Solide Ein-System-Zielarchitektur, aber Migration unfertig: falsche Base-URL, keine Redirects, tote Medien, Demo-Daten in Produktion |
| 🔧 DevOps & Infrastruktur | 🔴 | Kein Code im Repo, keine CI/CD, keine nachweisbaren Backups, kein Monitoring, GSC-Verifizierung vermutlich erloschen |
| 🔍 SEO (Technik) | 🔴 | 1.975 Seiten mit Canonical auf `naturbeobachter-portal.onrender.com` = Selbst-Deindexierung; robots.txt verweist auf fremde Sitemap |
| 📈 SEO (Strategie) | 🔴 | Sichtbarkeit −98 % (Core Updates Aug 2024 + Dez 2025), 0 geschätzte organische Klicks, aber: Recovery Juli 2025 beweist Rettbarkeit |
| ✍️ Content & Conversion | 🔴 | E-E-A-T-Profil der 2024 abgestraften Affiliate-Sites; veraltete „Test 2019/2023"-Inhalte; Portal-Seiten zu dünn |
| ⚡ Performance | 🔴 | Bild-Pipeline instabil (55+ Ressourcen mit HTTP 502, inkl. Logo), Magazin faktisch bilderlos, kein CDN erkennbar |
| 🛡️ Security | 🟡 | Kein bestätigter Vorfall; offene Punkte: Next.js-Version (CVE-2025-29927), Duplicate Origin, ungeschützte Export-APIs, Header-Härtung |
| ⚖️ DSGVO & Recht | 🔴 | Datenschutzerklärung sitewide 404 (Art. 12/13 DSGVO), Affiliate-Kennzeichnung nicht nachweisbar, iNaturalist-Bilder ohne Lizenz-Attribution, Kinderfotos + präzise Geodaten |
| 🎨 UX & Accessibility | 🔴 | Kernflüsse kaputt (Rangliste: 24/24 Links → 404), Magazin ohne Bilder, Social Sharing ohne og:image; A11y-Basis im Server-HTML solide |
| 🔗 Offpage & Backlinks | 🟡 | Nur 6–7 echte Linkdomains, davon zeigen die meisten auf tote Alt-URLs; kein toxisches Profil, kein Disavow nötig |
| 🤖 AI-Visibility (GEO) | 🔴 | 0 von 28 AI-Zitaten bei Kern-Keywords; einziges zitiertes Format: Original-Erfahrungsbericht (Bärenpark Worbis) — der strategische Hebel |

### Die 5 wichtigsten Erkenntnisse

1. **Der Canonical-Bug ist der Not-Aus-Schalter der Domain.** Alle 1.975 indexierbaren Seiten — Portal *und* migrierte Magazin-Inhalte — deklarieren per `rel=canonical` die Render-Preview-Domain `naturbeobachter-portal.onrender.com` als Original; zusätzlich verweist die robots.txt auf deren Sitemap. Google wird angewiesen, nicht naturbeobachter.de zu indexieren. Wahrscheinliche Ursache: Die App baut absolute URLs aus `RENDER_EXTERNAL_URL` statt aus einer gesetzten `SITE_URL`. **Ein Env-Var-Fix + ein Host-Redirect beheben das.**
2. **Der Sichtbarkeits-Kollaps ist forensisch geklärt und war nicht technisch bedingt:** August 2024 Core Update (0,006 → 0,0006 in zwei Wochen, exakt im Rollout-Fenster 15.08.–03.09.2024), partielle Recovery im June 2025 Core Update (bis 0,0051), vollständige Rücknahme im December 2025 Core Update. Das ist das dokumentierte Muster kleiner Affiliate-Sites ohne E-E-A-T-Signale. Die Recovery 2025 beweist: Die Domain ist nicht „verbrannt".
3. **Die Rechtslage ist der dringendste Einzelpunkt:** Die aus dem Footer jeder Seite verlinkte Datenschutzerklärung `/magazin/datenschutz` liefert 404 — bei einer kommerziellen Site mit US-Drittdiensten ein unmittelbar abmahn- und bußgeldrelevanter Zustand. Dazu: Amazon-Affiliate-Links ohne nachweisbare Werbekennzeichnung, ~180 iNaturalist-Fotos ohne CC-Attribution auf kommerzieller Site, identifizierbare Kleinkind-Fotos mit Ortskontext und offenem Geodaten-Export.
4. **Die Rettungsressourcen existieren noch:** Das alte All-Inkl-Konto ist DNS-nachweislich aktiv (NS/MX kasserver.com) — dort liegt vermutlich die komplette verlorene WordPress-Medienbibliothek (68+ tote Bilder) und die Alt-Datenbank. Vor jeder Kündigung: Vollbackup ziehen.
5. **Das Portal ist strategisch richtig — aber nur mit Qualitäts-Gate.** Karte, Schutzgebiete (aktuell ~1.400 programmatische Niedersachsen-Seiten), Foto-Spots und Artenprofile sind genau der nicht-kommerzielle Original-Content, den weder Amazon noch AI-Antworten bieten. Vor dem Rollout weiterer Bundesländer (Faktor 10+ mehr URLs) muss die Indexierungsstrategie stehen, sonst wiederholt sich das Thin-Content-Muster, das die Site 2024 abgestraft hat.

---

## 2. Deep Dive nach Abteilung

### 💻 Architektur & Development — 🔴

**Was gut ist:**
- Die Ein-System-Entscheidung (WordPress-Inhalte als `/magazin` in die Portal-App importieren statt Hybrid-Proxy) ist architektonisch richtig: keine Routing-Kollisionen, ein Design-System, eine Deploy-Einheit.
- Topologie rekonstruiert: `naturbeobachter.de` → A-Record 216.24.57.1 (Renders Apex-IP), direkt auf die Next.js-App (Turbopack-Build → Next.js 15.x); kein Proxy dazwischen, WordPress vollständig abgelöst.
- Die interne Verzahnung (globale Navigation über Magazin/Arten/Themen/Karte/Schutzgebiete/Galerie) ist kohärent; H1-/Titel-Hygiene abseits der Altlasten sauber.

**Tech Debt / Befunde:**
- **Root Cause Canonical-Bug (kritisch, verifiziert):** Da DNS direkt auf Render zeigt, kommt der korrekte Host-Header bei der App an — sie ignoriert ihn und baut absolute URLs aus einer falsch konfigurierten Base-URL. `RENDER_EXTERNAL_URL` enthält laut Render-Doku *immer* die onrender.com-URL, auch mit verbundener Custom Domain.
- **Zwei konkurrierende Slug-Generatoren:** `/rangliste` verlinkt Arten per `slugify(Anzeigename)` zur Laufzeit (→ `/arten/mäusebussard`, `/arten/kletterrose-/-vielblütige-rose` = 404), während die korrekten transliterierten Slugs (`/arten/maeusebussard`) parallel existieren. 24 interne 404s.
- **App crasht statt 404:** Alle 8 HTTP-500-Seiten sind verwaiste Demo-Seeds (`/entdeckungen/demo-rotfuchs` …), deren Datensätze teilgelöscht wurden; die Detail-Route wirft bei fehlendem Datensatz eine Exception statt `notFound()`. Referenzen in Arten-/Themen-/Galerie-Listen blieben bestehen.
- **Keine Redirect-Schicht für das WP-Erbe:** Alte Permalinks (`/spektive/…`, `/glossar/…`) stehen noch im Google-Index, sind aber nicht auf `/magazin/*` umgeleitet; `?attachment_id=`-URLs rendern als Homepage-Duplikate (Status 200 statt Redirect/410).
- **Datenimport-Hygiene:** Schutzgebiets-Seiten rendern Behörden-URLs ohne Schema (`www.nlwkn.niedersachsen.de/…` → wird als relativer Pfad aufgelöst = interne 404); mind. ein Template schreibt HTML-escaptes `&amp;` in URLs.

### 🔧 DevOps & Infrastruktur — 🔴

- **Der gesamte Produktions-Code existiert nur auf Render bzw. dem Entwickler-Rechner.** Das GitHub-Repo ist leer: keine Versionierung, keine CI/CD, kein Staging, keine Preview-Umgebung — ein Staging mit Basic-Auth hätte den Canonical- und den Datenschutz-404-Fehler vor dem Cutover gefangen.
- **Backups nicht nachweisbar** — bei einer App mit Nutzerkonten (`/login`, `/profil/boris`, `/sammelalbum`), Beobachtungsdaten und Foto-Uploads.
- **Google-Search-Console-Verifizierung vermutlich erloschen:** Kein `google-site-verification`-TXT-Record auf der Hauptdomain (die Schwester-Domain `natur-beobachter.de` hat einen); lief die Verifizierung über WP-Meta-Tag/HTML-Datei, ist sie seit dem Relaunch tot. Ohne GSC ist die gesamte Recovery blind.
- **E-Mail-Sicherheit lückenhaft:** DMARC `p=none` ohne `rua=`-Reporting, kein DKIM auf gängigen Selektoren, kein DNSSEC, kein CAA-Record. Der SPF-`a`-Mechanismus autorisiert seit dem DNS-Umzug die Render-Shared-IP als Mailversender.
- **`mail.naturbeobachter.de` zeigt auf Render** statt auf den kasserver-Mailhost — MX ist korrekt (Zustellung funktioniert), aber IMAP/SMTP-Clients mit diesem Hostnamen laufen ins Leere.
- **SSL:** Ablauf 25.09.2026 entspricht dem normalen Let's-Encrypt-90-Tage-Muster mit Render-Auto-Renewal — kein akuter Handlungsbedarf, aber Expiry-Monitoring als Fallback einrichten.
- **Kein externes Monitoring:** Die 8 dauerhaften 500er und der sitewide 404-Footer-Link blieben bis zum Crawl unbemerkt.

### 🔍 SEO Technik & Crawl-Forensik — 🔴

- **canonical_to_external = 1.975 (kritisch, verifiziert):** Stichproben bei Offset 0 und 1900 zeigen zu 100 % dasselbe Muster über alle URL-Typen: Portal-Routen, `/arten/*`, `/entdeckungen/*`, `/themen/*`, `/schutzgebiete/ni/*` (466/466 im Sample) und `/magazin/*`. Die robots.txt verweist zusätzlich auf `https://naturbeobachter-portal.onrender.com/sitemap.xml`.
- **Seiten-Explosion erklärt:** 324 Seiten (24.06., reines WordPress-Profil, 0 externe Canonicals) → 5.015 (01.07.). Im 698-URL-Sample: 66,8 % `/schutzgebiete/ni/*` (programmatisch aus NSG/LSG/FFH/Vogelschutz-Daten, bisher nur Niedersachsen), dazu 70 `/arten`, 60 `/entdeckungen` (inkl. `/teilen`- und `/drucken`-Varianten), 51 `/magazin`, 24 `/themen`.
- **noindex-Logik inkonsistent (853 URLs):** Schutzgebiete nicht typ-rein gegated (LSG 5/5 noindex, FFH 2/100), einzelne Kern-Artenseiten (buchfink, feuersalamander) noindex, `/teilen`-/`/drucken`-Varianten noindex aber ohne Canonical auf die Hauptseite.
- **Fehlerbild:** 44× 404 (davon 24 Rangliste-Slug-Bug, 10 NLWKN-Schema-Bug, 9+ WP-Altlasten), 8× 500 (Demo-Seeds), 68 tote Bilder (fast alle `/wp-content/uploads/*`), 136 broken external links (überwiegend Amazon-Bot-Blocking-503 = False Positive, aber: Affiliate-Links sind generische `amazon.de/s?k=`-Suchlinks mit unkodierten Leerzeichen statt ASIN-Produktlinks), 1.381 externe 3xx-Links.
- **Google-Index-Realität (Gap-Check, verifiziert):** `site:`-Abfragen zeigen ausschließlich die alte WordPress-Struktur — keine einzige `/magazin`- oder Portal-URL ist im Index angekommen. `site:naturbeobachter-portal.onrender.com` = 0 Treffer. **Das Zeitfenster für den Fix ist offen.**

### 📈 SEO Strategie & Sichtbarkeits-Forensik — 🔴

Timeline (SISTRIX Sichtbarkeitsindex, wochengenau):

| Datum | SI | Ereignis |
|---|---|---|
| 12.08.2024 | 0,0060 | Allzeit-Peak |
| 19.08.2024 | 0,0028 | **August 2024 Core Update** (Rollout 15.08.–03.09.) |
| 26.08.2024 | 0,0006 | −90 % in zwei Wochen |
| Sep 2024 – Jun 2025 | ~0,0006–0,0015 | Seitwärtsbewegung |
| 21.07.2025 | 0,0051 | **June 2025 Core Update**: partielle Recovery (~85 % des Peaks) |
| Aug–Dez 2025 | 0,0044 → 0,0007 | Erosion der Recovery |
| 22.12.2025 | 0,0001 | **December 2025 Core Update** (Rollout 11.–29.12.) löscht die Rest-Sichtbarkeit |
| 29.06.2026 | 0,0001 | Status quo; Keywords 477 → 27 (−94 % in 6 Monaten), Top-10-Keywords 81 → 3 |

- **Wirtschaftlich ist der organische Kanal tot:** SISTRIX-Traffic-Schätzung 0 Klicks; beste Rest-Rankings: „aldi spektiv 2019 test" (Pos. 6), „kinderfernglas stiftung warentest" (Pos. 10).
- **Träger-Content identifiziert** (Rankings 08/2024 vs. heute): `/spektive/spektive-fuer-sportschuetsen/` (Pos. 1–5 → 44), Feldhase-Artikel (Pos. 2–5 für ~15 Keywords → komplett weg), `/spektive/spektive-ratgeber/` (Pos. 2–4 → 76), Kowa TSN-501 (Pos. 1–5 → weg), Kinderfernglas (Pos. 5 → 10–61). Das ist die Recovery-Prioritätenliste.
- **Content-Profil = exakt das abgestrafte Muster:** Discounter-Angebots-Reviews von 2016–2019, „Test"-Anspruch ohne Testnachweis, anonymer Vorname-Autor. Das August-2024-Update zielte laut Google explizit auf „content made to perform well on Search".
- **SERP-Realität:** Wettbewerber sind Wikipedia, Amazon, MediaMarkt, Hersteller (Bresser), Fachhändler (optik-pro.de, Frankonia) und Verbände (NABU, LBV) — generische „Test/Kaufen"-Keywords sind gegen dieses Feld nicht gewinnbar. Realistische Quick Wins liegen im Erlebnis-Content: „bärenpark worbis bewertung" Pos. 13 bei Competition 5, „fernglas kinder media markt" Pos. 17 bei Competition 2.
- **Einordnung der Fallhöhe:** Der Peak 0,006 war ein kurzlebiger 5-Wochen-Ausreißer; die langjährige Baseline lag bei ~0,001–0,003. Recovery-Ziel realistisch definieren: nachhaltig oberhalb der alten Baseline, mit dem Portal als Wachstumstreiber — nicht „zurück zum Peak".

### ✍️ Content, E-E-A-T & Conversion — 🔴

- **Startseite wurde stillschweigend zur KI-App:** Neuer Title „Naturbeobachter · Bild-Intelligenz", Description wirbt mit „GEO-optimiertes JSON-LD" — Insider-Jargon, der die Kernzielgruppe (Naturfreunde) nicht abholt und die alte Value-Prop (Optik-Beratung) unsichtbar macht. Der Titel dupliziert sich zudem auf 10 URLs (9 `?attachment_id`-Relikte).
- **E-E-A-T-Risikoprofil (verifiziert):** Autor „Boris" ohne Nachname auf `/ueber-uns/`, Selbstauskunft Hobby-Fotograf mit fachfremdem Beruf, keine Testmethodik-Seite, „Test"-Rankings ohne belegbare Tests. Gleichzeitig existiert echtes Experience-Rohmaterial (eigene Reiseberichte Geiranger/Island/Bärenpark, eigene Naturfotos) — es wird nur nicht als Beweis eingesetzt.
- **Veraltete Money-Titles:** „Die besten Ferngläser mit Entfernungsmesser **2023** kaufen" (Jahreszahl sogar im URL-Slug) im Juli 2026.
- **Portal-Seiten sind Thin Content:** `/arten` 94 Wörter, `/themen` 19, `/rangliste` 81, `/daten` 114 — bei Meta-Descriptions, die „Steckbriefe, Beobachtungen und häufige Fragen" versprechen. Erwartungsbruch statt Conversion.
- **Themenportfolio zerfasert:** Island-Reise-Logistik (Keflavik Airport, Mietwagen — Pos. 68–79, kommerzieller Wert null) verwässert die Optik-Autorität. Reiseberichte nicht löschen, sondern per „Meine Ausrüstung vor Ort"-Block an den Optik-Kern koppeln.
- **Conversion-Priorität richtig setzen:** Mit 2 Top-10-Rankings gibt es kaum Traffic zum Konvertieren. CRO-Maßnahmen (Vergleichstabellen, CTA-Copy „Aktuellen Preis prüfen*" + Sternchen-Disclosure, „Für wen geeignet"-Blöcke) auf die 3–5 Seiten mit Rest-Traffic konzentrieren; kein Budget in breite CRO vor der Ranking-Rückkehr.

### ⚡ Performance — 🔴

- **Bild-Pipeline produktiv instabil (kritisch, verifiziert):** `/logo.png` und `/logo-mark.png` liefern HTTP 502; ganze Slug-Gruppen der On-the-fly-Pipeline `/img/<slug>/…?size=thumb|radar|species` fallen geschlossen aus (mind. 55 von ~500 gesichteten Ressourcen mit 502). Diese 502er tauchen in keiner SISTRIX-Issue-Kategorie auf und sind im Dashboard unterrepräsentiert. Muster passt zu Timeout/Absturz der Bildverarbeitung (Sharp-Resizing) auf einer knapp dimensionierten Render-Instanz.
- **Magazin faktisch bilderlos:** Alle `/wp-content/uploads/*`-Referenzen tot (68× 404 + mind. 30× 502) — die Affiliate-Reviews (Kerngeschäft) sind visuell entwertet.
- **Kein CDN/Edge-Cache erkennbar** bei 15-facher Seitenzahl und SSR: Im kompletten Ressourcen-Katalog keine Spur eines CDN-Hosts; die gruppenweisen 502 passen zum Muster einer überlasteten Einzelinstanz. (Konkrete Render-Planstufe von außen nicht messbar — Hypothese.)
- **~180 iNaturalist-Bilder hotgelinkt** (bis 299 KB, nur JPEG, keine srcset-/Format-Kontrolle, zwei zusätzliche Third-Party-Hosts) — vermutliche LCP-Kandidaten auf `/arten/*` und `/entdeckungen/*`.
- **OG-/Share-Bild-Generator verschwendet Ressourcen:** 5–6 serverseitig gerenderte Varianten pro Entdeckung; `?format=square` wird nachweislich ignoriert (13/15 Paare byte-identisch → same_img_content=42).
- **JS-Architektur ist okay:** 8–11 Chunks/Seite sind Next.js-typisch und unter HTTP/2 nachrangig — den SISTRIX-Hinweis „combine_js_files" (1.196×) *nicht* wörtlich umsetzen; stattdessen Bundle-Analyse und `dynamic()` für die Karten-Komponente.
- **Voll-Daten-Exporte crawlbar:** `/api/dataset?format=csv|geojson`, `/api/observations.geojson` als `<a href>` verlinkt — DB-teure Endpunkte für jeden Bot erreichbar.

### 🛡️ Security — 🟡

Kein bestätigter Vorfall; aktives Scannen war nicht möglich (Bewertung crawl-/recherche-basiert):

- **Next.js-Version prüfen (Hypothese mit hoher Relevanz):** Stack ist Next.js 15.x (Turbopack-Chunk im Production-Build). CVE-2025-29927 (CVSS 9.1, Middleware-Authorization-Bypass via `x-middleware-subrequest`-Header) betrifft u.a. 15.0.0–15.2.2; die App hat einen Auth-Bereich (`/login`, `/profil`). Version intern prüfen, ggf. sofort auf ≥ 15.2.3 patchen; übergangsweise den Header am Edge blocken.
- **Duplicate Origin:** `naturbeobachter-portal.onrender.com` bleibt bei Render standardmäßig neben der Custom Domain aktiv — zweite, direkt adressierbare Kopie der App (und die Canonicals adeln sie auch noch als Original).
- **Offene Export-APIs:** Der Parameter `status=confirmed` deutet auf einen Moderations-Workflow hin — sicherstellen, dass ohne/mit manipuliertem Statuswert keine unbestätigten/privaten Beobachtungen, exakten Koordinaten oder Melder-Daten ausgeliefert werden. Rate-Limiting einziehen.
- **500er als Info-Leak-Risiko:** Fehlerseiten dürfen keine Stacktraces/Framework-Details preisgeben (nicht live verifizierbar).
- **Security-Header (Hypothese):** Next.js setzt CSP/HSTS/X-Frame-Options nicht per Default — in `next.config.js` `headers()` nachrüsten und per `curl -I`/securityheaders.com verifizieren.
- **SSL:** Auto-Renewal-Muster intakt (s. DevOps); Verantwortlichkeit klären, Monitoring als Fallback.

### ⚖️ DSGVO & Recht — 🔴

*(Hinweis: Analyse ist keine Rechtsberatung; für die Umsetzung anwaltlichen Rat einholen.)*

- **🚨 Datenschutzerklärung = 404 (kritisch, verifiziert):** `/magazin/datenschutz` liefert 404 und ist aus dem Footer von >100 Seiten verlinkt (Impressum existiert und verlinkt selbst auf die tote URL). Informationspflichten nach Art. 12/13 DSGVO werden aktuell nicht erfüllt — unmittelbar abmahn- und bußgeldrelevant. Beim Wiederaufbau inhaltlich auf die neue Realität erweitern: Render/US-Hosting (AVV, SCCs/DPF), iNaturalist/AWS-Einbindung, Open-Data-API, Server-Logs.
- **Affiliate-Kennzeichnung nicht nachweisbar (§ 5a Abs. 4 UWG):** Template-generierte `amazon.de/s?k=…&tag=naturbeobachter02-21`-Links auf Entdeckungs-Seiten („passendes Equipment") ohne auffindbaren „Anzeige"/„Werbung"-Hinweis; auch der Amazon-PartnerNet-Pflichttext („Als Amazon-Partner verdiene ich…") fehlt in allen Snippets — Kontosperrungsrisiko. Da zentrales Template: eine Änderung fixt alle Seiten.
- **~180 US-Bild-Hotlinks (verifiziert):** static.inaturalist.org / inaturalist-open-data.s3.amazonaws.com mit 27.596 Einbindungsvorgängen — Besucher-IPs fließen an US-Server (Analogie LG München I, Google-Fonts-Urteil). Lösung: über den bereits existierenden eigenen `/img`-Proxy ausliefern.
- **Urheberrecht iNaturalist (verifiziert):** Fotos gehören den Fotografen (überwiegend CC-BY/CC-BY-NC; static.inaturalist.org hostet gerade *nicht* offen lizenzierte Bilder). Kommerziell genutzte Site + CC-BY-NC = Lizenzverstoß-Risiko mit real durchsetzbaren Foto-Abmahnungen. Attribution pro Bild + Lizenzfilter (nur CC0/CC-BY/CC-BY-SA) in die Pipeline.
- **Geodaten & Familie:** Exakte Koordinaten inkl. „Garten"-Spots + offener CSV/GeoJSON-Export erlauben Wohnort-Rückschlüsse; identifizierbare Kleinkind-Fotos mit Alt-Text und Ortskontext inkl. generierter Share-Bilder (Persönlichkeitsrecht des Kindes; bei geteiltem Sorgerecht Zustimmung beider Elternteile). Geo-Unschärfe (iNaturalist-„obscured"-Muster) für Wohnumfeld-Spots und geschützte Arten (Stattliches Knabenkraut, Eisvogel).
- **Positiv:** Crawl fand keine Cookies, kein Google Fonts, kein Analytics/GTM, keine YouTube-Embeds — die Site ist möglicherweise tracking-frei (im echten Browser verifizieren; `/karte`-Tiles laden per JS). Falls bestätigt: kein Consent-Banner nötig — als Wettbewerbsvorteil dokumentieren („keine Cookies, kein Tracking").

### 🎨 UX & Accessibility — 🔴

- **Kaputte Kernflüsse (alle verifiziert):** Rangliste → 24/24 Arten-Links = 404; Magazin + Startseite mit toten Bildern; Datenschutz-Link sitewide 404; Schutzgebiets-Quellenlinks laufen intern ins Leere.
- **Social Sharing wertlos auf Hubs:** og:image und og:url fehlen auf Startseite, `/arten`, `/magazin`, `/themen`, `/rangliste`, `/daten` — für eine bildgetriebene Plattform ist das Share-Preview der wichtigste organische Verbreitungskanal. (Entdeckungs-Detailseiten haben vollständige OG-Tags.)
- **A11y-Signale aus dem Crawl:** Positiv — 0 fehlende Alt-Attribute im Server-HTML, saubere H1/Titel-Struktur. Prüfbedarf: Such- und Logo-Link ohne Linktext (aria-label?), Emoji in Linklabels, Karten-Teaser als Mega-Links mit >200 Zeichen zugänglichem Namen (WCAG 2.4.4).
- **BFSG-Einordnung:** Als reine Content-/Affiliate-Site ohne eigenen Vertragsabschluss wahrscheinlich nicht anwendungspflichtig (zzgl. Kleinstunternehmer-Ausnahme) — neu bewerten bei Shop/Premium-Konten. WCAG 2.1 AA trotzdem als Standard setzen; größte ungetestete Risiken: Karten-UI (Tastatur, Listen-Alternative — die Listen-Routen existieren bereits, nur verknüpfen!) und Galerie (Fokus-Trap, CLS, Touch-Targets).
- **IA-Aufräumbedarf:** `/themen` mischt Alt-Produktkategorien (spektive, wetterstationen) mit neuen Naturkategorien, teils semantisch doppelt (amphibien vs. amphibien-reptilien); dünnster Hub der Site (19 Wörter).

### 🔗 Offpage & Backlinks — 🟡

- **Profil extrem dünn, aber sauber:** 32 Backlinks von ~27 Domains, davon ~20 ambientes Scraper-/Linkverkaufs-Rauschen (identische Netzwerke verlinken auch Konkurrent spektiv.org) — **kein Disavow nötig**. Bleiben 6–7 echte Linkgeber.
- **Die wertvollsten echten Links verpuffen:** wuu.de → `/fernglaeser/` (404), uni-online.de → `/tiere/`, fotogalerie-naturpur.de → `/bilder/`, meine-safari.com → `/fernglaeser/kinderfernglas-kaufen/` — alle auf Alt-Struktur vor der `/magazin`-Migration. Die Redirect-Map rettet vorhandene Link-Equity ohne einen einzigen neuen Link.
- **Benchmark:** optik-pro.de hat 55+31 verweisende Domains allein auf der Startseite; für transaktionale Keywords ist das Profil chancenlos. spektiv.org zeigt den erreichbaren Pfad: Foren (forum.lbv.de, birdnet-forum.de), Birding-Blogs, Fachhändler, die einen Referenz-Guide verlinken.
- **5 realistische Linkquellen:** (1) NABU-/LBV-Ökosystem (Schutzgebiets-Verzeichnis + Karte als Tool für Gebietsvorstellungen anbieten), (2) NLWKN-/Behörden-Datenpartnerschaft (Voraussetzung: die aktuell kaputten Quell-Links fixen), (3) Foto-Communities (fotogalerie-naturpur.de reaktivieren, naturfotografen-forum.de, GDT-Regionalgruppen), (4) definitiver Digiskopie-/Adapter-Guide für Händler, (5) Fachforen-Präsenz als Person.

### 🤖 AI-Visibility / GEO — 🔴

- **Status:** 3 dokumentierte AI-Zitate insgesamt (2× ChatGPT, 1× Google AI Overview) — alle drei zum Original-Reisebericht Bärenpark Worbis, null zum Affiliate-Kern. Bei der Entität „Spektiv": fotosiegl.de 10 Zitate, faz.net 8, naturbeobachter.de 0 von 28.
- **Google AI Mode beantwortet die Kern-Keywords selbst** („spektiv test" → kompletter Kaufratgeber mit Swarovski/Kowa/Leica-Empfehlungen) und zitiert nur Quellen mit eigenen Daten. Zusätzlich doppelte Kannibalisierung: 12–18 PRODUCTS-Elemente + bis zu 21 People-also-ask-Blöcke in den transaktionalen SERPs, teils nur 9 organische Treffer.
- **Ehrliche Einordnung:** AI Overviews sind *nicht* der Haupttreiber des Kollapses (nur 4 von 18 Rest-Keywords betroffen) — erst Index-Blocker beheben, dann GEO in jeden neuen Inhalt einbauen, kein separates „AI-Verteidigungs"-Projekt.
- **Der Worbis-Beweis:** Faktenreiche Original-Erfahrungsberichte (Besuchsdauer, Hunde-Regeln, Parkplan) werden zitiert. Das Format skalieren: Erfahrungsberichte zu Schutzgebieten/Hotspots mit strukturierten FAQ-Blöcken (FAQPage-Schema) — Synergie mit den Portal-Daten.
- **Marke existiert nicht als Entität** („Naturbeobachter" → not found; Wettbewerber-Marken werden namentlich empfohlen). Organization-/Person-Schema, Autorenprofil, sameAs-Verweise, perspektivisch Wikidata.
- **Kein AI-Tracker konfiguriert** — 20–30 Prompts aufsetzen (Kaufberatung, Original-Daten-Themen, Brand), fotosiegl.de/optik-pro.de als Vergleich mittracken.

---

## 3. Action Plan (priorisiert)

### 🔥 Phase 0 — Notfall-Fixes (diese Woche; Reihenfolge beachten)

**1. Base-URL der App fixen (der wichtigste Einzelfix, ~15 Minuten):**
Im Render-Service eine Env-Var setzen und im Code verwenden — nie auf `RENDER_EXTERNAL_URL` zurückfallen:

```bash
# Render Dashboard → Environment
SITE_URL=https://naturbeobachter.de
```

```ts
// app/layout.tsx (Next.js App Router)
export const metadata = {
  metadataBase: new URL(process.env.SITE_URL ?? 'https://naturbeobachter.de'),
};
// Dasselbe für sitemap.ts, robots.ts, OG-URLs und JSON-LD prüfen.
```

**2. Duplicate Origin schließen (Host-Redirect in `middleware.ts`):**

```ts
import { NextRequest, NextResponse } from 'next/server';

export function middleware(req: NextRequest) {
  const host = req.headers.get('host') ?? '';
  if (host.endsWith('.onrender.com')) {
    return NextResponse.redirect(
      new URL(req.nextUrl.pathname + req.nextUrl.search, 'https://naturbeobachter.de'),
      301
    );
  }
  return NextResponse.next();
}
```

**3. Datenschutzerklärung wiederherstellen** (`/magazin/datenschutz` oder `/datenschutz` mit 301 + Footer-Link korrigieren), Inhalt auf Portal-Realität erweitern (Render, iNaturalist/AWS, Open-Data-API, Logs). Impressum auf § 5-DDG-Vollständigkeit prüfen.

**4. Google Search Console per DNS-TXT verifizieren** (überlebt jeden Relaunch), Indexabdeckung prüfen, neue Sitemap einreichen — erst nach Fix 1, sonst reicht man die falschen Canonicals ein.

**5. All-Inkl-Vollbackup ziehen, BEVOR irgendetwas gekündigt wird** (KAS/FTP: Webspace inkl. `wp-content/uploads` + Datenbank). Uploads dann unter identischem Pfad `/wp-content/uploads/*` im Portal statisch ausliefern (erspart das Umschreiben aller Bild-URLs) — behebt 68+ tote Bilder in einem Schritt.

**6. Redirect-Map für das WP-Erbe (`next.config.js`):**

```js
async redirects() {
  return [
    {
      source: '/:cat(spektive|fernglaeser|glossar|teleskope|wildkameras|unterwegs|lupen|entfernungsmesser|vogelhaeuser|wetterstationen|digiskopie|tiere|videos|urlaub)/:slug*',
      destination: '/magazin/:cat/:slug*',
      permanent: true,
    },
    { source: '/bilder', destination: '/galerie', permanent: true },
    // ?attachment_id=* → Startseite per 301 (statt 200-Duplikat) bzw. 410
  ];
}
```

**7. Affiliate-Kennzeichnung nachrüsten** (zentrales Template): „Anzeige"-Label am Link-Block + Amazon-PartnerNet-Pflichttext sichtbar; mittelfristig Such-Links (`/s?k=`) auf ASIN-Produktlinks umstellen (Konversion + PartnerNet-Konformität).

**8. App-Hygiene:** Demo-Seeds vollständig löschen (inkl. Referenzen) und Detail-Route mit `notFound()` härten (behebt alle 8× 500); Rangliste auf gespeicherten Slug umstellen (behebt 24× 404); NLWKN-Links mit `https://`-Prefix normalisieren; Logo als statisches Asset aus `/public` serven.

**9. Kinderfotos entscheiden:** Aus öffentlicher Galerie/Share-Templates entfernen oder unkenntlich machen, mindestens von präzisen Geodaten entkoppeln.

**10. Next.js-Version prüfen** — falls < 15.2.3: sofort patchen (CVE-2025-29927).

### 🟡 Phase 1 — Stabilisierung & Fundament (2–8 Wochen)

- **Code ins Repo + Pipeline:** Sofort pushen (`apps/portal`, `content/magazin`, `infra/render.yaml`, `.github/workflows/`); Render Blueprint mit `SITE_URL`, Region Frankfurt, Health-Check; GitHub Actions (lint/typecheck/build); Staging-Service mit Basic-Auth + `X-Robots-Tag: noindex`; Postgres-Backups (Render PITR + eigener `pg_dump`-Cron auf Object Storage); Sentry + Uptime-Monitoring (inkl. SSL-Expiry-Alert < 14 Tage, Statuscode-Check auf eine Entdeckungs-Detailseite).
- **Bild-Pipeline strukturell:** Derivate (thumb/radar/species) beim Upload vorgenerieren, aus Object Storage + CDN ausliefern (`Cache-Control: public, max-age=31536000, immutable`); iNaturalist-Bilder durch den eigenen Proxy mit Format-Negotiation (AVIF/WebP), Attribution und Lizenzfilter (nur CC0/CC-BY/CC-BY-SA); `format=square`-Bug fixen; ISR/SSG für Arten-, Schutzgebiets- und Magazin-Seiten statt SSR pro Request; CDN vor die Domain (Achtung: dann `X-Forwarded-Host` korrekt behandeln, sonst kehrt der Canonical-Bug zurück).
- **Indexierungsstrategie dokumentieren und konsistent machen:** Qualitäts-Gate für programmatische Schutzgebiets-Seiten (nur Seiten mit eigenem Mehrwert indexierbar), noindex von Kern-Artenseiten entfernen sobald Substanz da ist, `/teilen`/`/drucken` mit Canonical auf Hauptseite oder robots-Disallow, `/api/` in robots.txt disallowen, Umlaut-Slug-Duplikate 301en, Sitemap segmentieren (Monitoring pro Segment).
- **Content-Konsolidierung (Kern der Core-Update-Recovery):** Discounter-Reviews 2016–2019 löschen oder in einen gepflegten Evergreen-Ratgeber konsolidieren (301); die 6 Träger-URLs modernisieren (aktuelle Modelle, eigene Feldfotos, „geprüft 07/2026"-Muster); Jahreszahlen aus Slugs verbannen; „Test"-Seiten ohne Hands-on ehrlich in „Vergleich/Kaufberatung" umbenennen; Bärenpark-Worbis- und Kinderfernglas-Artikel als Quick-Win-Kandidaten (Pos. 13/17) gezielt updaten.
- **E-E-A-T-Layer:** Autorenbox mit vollem Namen/Foto/Bio unter jedem Ratgeber, „So entstehen unsere Empfehlungen"-Seite, Reiseberichte als Experience-Beweis in Produkt-Content einbetten, Organization/Person-Schema mit sameAs.
- **Startseiten-Copy:** Nutzernutzen statt Jargon — z. B. Title „Naturbeobachter.de – Tiere & Pflanzen per Foto bestimmen + die richtige Optik finden"; alte Value-Prop (Optik-Beratung) sichtbar halten; `?attachment_id`-Duplikate redirecten.
- **UX/A11y-Paket:** og:image/og:url auf allen Hubs (Default-Visual 1200×630), Such-/Logo-Link mit aria-label, Karten-Teaser-Linkstruktur, Themen-Taxonomie bereinigen (301-Merges), Bild-Fallback-Platzhalter mit width/height, Lighthouse-Mobile-Run auf `/karte` und `/galerie` als Abnahmekriterium.
- **Security-Härtung:** `headers()` in `next.config.js` (HSTS, X-Frame-Options/frame-ancestors, nosniff, Referrer-Policy, Permissions-Policy, CSP report-only → enforce), Export-APIs mit Server-seitigem `status=confirmed`-Zwang + Koordinaten-Unschärfe + Rate-Limit, Fehlerseiten ohne Stacktraces.
- **E-Mail/DNS:** DKIM aktivieren, DMARC mit `rua=` → nach 4–6 Wochen `p=quarantine` → `p=reject`; SPF-`a`-Mechanismus entfernen; `mail.`-Subdomain auf kasserver zurücksetzen; DNSSEC + CAA (`letsencrypt.org` — vorher mit Render verifizieren); `natur-beobachter.de` per 301 auf die Hauptdomain.
- **Mess-Stack:** Cookieless Analytics (Plausible/Matomo — passt zur Tracking-frei-Positionierung), SISTRIX AI-Tracker (20–30 Prompts), Render-Log-Drains; SISTRIX-Nachprüfungen nach Quota-Reset (Wettbewerbs-Benchmark, Brand-Suchvolumen, Ressourcen-/Tracking-Gegenprobe).

### 🟢 Phase 2 — Strategie & Wachstum (3–12 Monate)

- **Portal als Differenzierungs-Asset ausbauen:** Foto-Spots + konkretes Kamera-/Optik-Setup pro Spot = einzigartige Brücke zwischen Portal und Affiliate-Kern („Diese Optik brauchst du hier"); Artenprofile mit eigenen Fotos und Beobachtungsdaten als zitierfähigen Original-Content; Schutzgebiets-Rollout auf weitere Bundesländer **erst nach** bewährtem Qualitäts-Gate und ISR-Strategie (16 Länder ≈ Faktor 10+ URLs).
- **Keyword-Strategie neu ausrichten:** Weg von „test/kaufen"-Head-Terms (Shopping-Grids + AI Mode + Händler-Übermacht), hin zu Erlebnis-/Standort-Content, Digiskopie-Praxiswissen und lokalen Beobachtungsthemen, wo die Portal-Daten ein Alleinstellungsmerkmal sind.
- **GEO-Grundausstattung:** AI-Crawler in robots.txt erlauben (GPTBot, OAI-SearchBot, ClaudeBot, PerplexityBot, Google-Extended), llms.txt mit Site-Profil und Top-Ressourcen, Dataset-Schema für Schutzgebiets-/Spot-Daten, FAQPage/HowTo in Ratgebern, extrahierbare Fakten-Blöcke am Seitenanfang (das Worbis-Muster), Server-Logs auf AI-Crawler auswerten.
- **Linkaufbau (nach Canonical-Fix):** NABU/LBV-Ökosystem, NLWKN-Datenpartnerschaft, Foto-Communities, Digiskopie-Referenz-Guide für Händler, Fachforen-Präsenz. Realistisches Ziel: 15–30 echte themenrelevante Domains in 12 Monaten (= Verdreifachung).
- **Monetarisierung diversifizieren:** ASIN-Links statt Suchlinks, PartnerNet-Status prüfen, Fachhändler-Partnerprogramme, Newsletter als eigener Kanal, perspektivisch Portal-Features (Vereins-Kooperationen, Premium-Spots).
- **Marke & Kanäle:** Entitätsaufbau (Wikidata, konsistente Autorenprofile), YouTube-Kanal für die vorhandenen Naturvideos, verfügbare Social-Handles sichern (@naturbeobachter auf Instagram ist bereits fremdbelegt), Pinterest als Natur-/Optik-Nische prüfen.
- **Erfolgsmessung:** Recovery wird erst mit einem Core-Update-Rollout sichtbar — Erwartungshorizont 6–12 Monate; vor dem nächsten Update müssen messbare Qualitätsänderungen live sein, sonst wiederholt sich das Dezember-2025-Muster. Ziel: nachhaltig über der alten Baseline (~0,002–0,003 SI), nicht der 5-Wochen-Peak von 2024.

---

## 4. Offene Punkte / Datenlücken

Nicht prüfbar in dieser Audit-Umgebung (vom Betreiber nachzuziehen):
- **Live-HTTP:** Response-Header (HSTS/CSP/X-Robots-Tag), tatsächliches Redirect-Verhalten, robots.txt-/sitemap.xml-Inhalt, Lighthouse/CrUX-Felddaten.
- **Zugänge:** Google Search Console (Indexabdeckung, manuelle Maßnahmen!), Amazon-PartnerNet-Status, Render-Dashboard (Next.js-Version, AVV, Region, Logs zu den 502/500ern), All-Inkl-KAS (Backup!).
- **SISTRIX-Quota:** Wettbewerbs-Benchmark (VI-Vergleich spektiv.org & Co.), Brand-Suchvolumen und die Ressourcen-Gegenprobe auf Tracking-Skripte liefen in die Tagesquota — nach Reset nachholen.
- **Browser-Prüfung:** Cookie-/localStorage-Verhalten (insb. `/karte`-Tiles), Consent-Bedarf, A11y-Live-Tests (Tastatur, Kontrast, Screenreader).

---

## Anhang: Verifikations-Protokoll

34 als *critical*/*high* eingestufte Befunde wurden von unabhängigen Prüf-Agenten adversarial gegengeprüft (Auftrag: aktiv widerlegen). Ergebnis: 28× CONFIRMED (unabhängig reproduziert), 6× PLAUSIBLE (plausibel, aber ohne Live-Zugriff nicht hart belegbar), 0× REFUTED. Rohdaten: `audit-data/findings.json`, Sichtbarkeits-Zeitreihe: `audit-data/visindex-history.csv`.
