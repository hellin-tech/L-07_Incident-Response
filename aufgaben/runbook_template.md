# NovaTech Runbook: Hohe API Error Rate

## Incident-Typ
Produktions-API Fehlerrate ueber 5%

## Severity
TODO: Ordne einen Severity-Level zu (SEV1-SEV4)

## Voraussetzungen
- Zugang zu: TODO (welche Systeme/Tools?)
- Rechte: TODO (welche Berechtigungen?)
- Kontakte: TODO (wen kontaktieren bei Eskalation?)

## Diagnose-Schritte

### Schritt 1: Alert verifizieren
```
# TODO: Welche Grafana/Prometheus-Abfrage bestaetigt den Alert?
# Pruefe: Ist der Alert echt oder ein False Positive?
```
Erwartetes Ergebnis: TODO

### Schritt 2: Auswirkung einschaetzen
- Betroffene Benutzer: TODO (wie ermitteln?)
- Betroffene Services: TODO (wie ermitteln?)
- Business Impact: TODO

### Schritt 3: Ursache eingrenzen
```
# TODO: Welche Logs pruefst du zuerst?
# Kibana-Abfrage:
```

```
# TODO: Welche Metriken pruefst du?
# Prometheus-Abfrage:
```

```
# TODO: Welche Traces pruefst du?
# Jaeger-Suche:
```

### Schritt 4: Sofortmassnahme (Mitigation)
- Option A: TODO (z.B. Rollback?)
- Option B: TODO (z.B. Scaling?)
- Option C: TODO (z.B. Feature-Flag?)

### Schritt 5: Loesung verifizieren
```
# TODO: Wie stellst du sicher, dass das Problem behoben ist?
```

## Eskalation
- Nach 15 Min ohne Fortschritt: TODO
- Nach 30 Min ohne Fortschritt: TODO
- Bei Datenverlust: TODO

## Kommunikation
- Internes Update alle: TODO Minuten
- Statuspage aktualisieren: TODO (ja/nein, wann?)
- Kunden-Kommunikation: TODO (ab welchem Severity?)
