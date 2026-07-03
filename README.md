# naturbeobachter.de

Repository für die Website [naturbeobachter.de](https://naturbeobachter.de).

## 📋 Audit (Juli 2026)

Ein holistisches Full-Team-Audit der Live-Site liegt vor:

- **[AUDIT-REPORT.md](./AUDIT-REPORT.md)** — Executive Summary (Ampelsystem), Deep Dives für 11 Fachbereiche, priorisierter Action Plan mit Code-Beispielen
- [audit-data/findings.json](./audit-data/findings.json) — alle 115 strukturierten Einzelbefunde inkl. Verifikations-Urteilen
- [audit-data/visindex-history.csv](./audit-data/visindex-history.csv) — SISTRIX-Sichtbarkeitsindex-Zeitreihe 2024–2026

> ⚠️ Dieses Repo war zum Audit-Zeitpunkt leer. Wichtigste DevOps-Empfehlung des Audits:
> Den Quellcode der Portal-App (Next.js auf Render) hierher pushen und CI/CD, Staging
> und Backups aufsetzen — Details in AUDIT-REPORT.md, Abschnitt „DevOps & Infrastruktur".
