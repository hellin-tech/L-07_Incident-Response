# Loesung: Post-Mortem Naechtlicher API-Ausfall

## Incident-Zusammenfassung

| Feld | Wert |
|------|------|
| Datum | Freitag, 23:47 Uhr |
| Dauer | 93 Minuten (23:47 - 01:20) |
| Severity | SEV2 |
| Incident Commander | Tom Richter |
| Betroffene Services | Produktions-API, Auftragsverarbeitung |
| Betroffene Kunden | ~120 Kunden mit fehlgeschlagenen Auftraegen |

## Timeline

| Uhrzeit | Ereignis | Wer |
|---------|----------|-----|
| 23:47 | Grafana-Alert: Error Rate > 5% | Automatisch |
| 23:52 | Tom erhaelt PagerDuty-Benachrichtigung | Tom |
| 23:55 | Tom beginnt Diagnose, kein Runbook vorhanden | Tom |
| 00:15 | Ursache vermutet: DB Connection Pool erschoepft | Tom |
| 00:30 | Pod-Restart bringt keine Besserung | Tom |
| 00:45 | Nina hinzugezogen, findet Memory Leak in neuem Feature | Nina |
| 01:00 | Rollback auf vorherige Version via kubectl | Tom |
| 01:15 | Error Rate sinkt unter 1% | Automatisch |
| 01:20 | Incident als resolved markiert | Tom |

## 5-Why-Analyse
1. Warum Error Rate hoch? → DB-Connections erschoepft
2. Warum Connections erschoepft? → Memory Leak haelt Connections offen
3. Warum Memory Leak? → Neues Feature schliesst DB-Connections nicht korrekt
4. Warum nicht erkannt? → Kein Load-Test vor Deployment
5. Warum kein Load-Test? → CI/CD-Pipeline hat keinen Performance-Test-Schritt

## Action Items

| # | Beschreibung | Prio | Verantwortlich | Deadline |
|---|-------------|------|----------------|----------|
| 1 | Runbook erstellen fuer "Hohe Error Rate" | Hoch | Tom | 1 Woche |
| 2 | Load-Test in CI/CD-Pipeline integrieren | Hoch | Nina | 2 Wochen |
| 3 | DB Connection Pool Monitoring hinzufuegen | Mittel | Tom | 1 Woche |
| 4 | Memory Leak im Feature fixen (nicht nur rollback) | Hoch | Nina | 3 Tage |
