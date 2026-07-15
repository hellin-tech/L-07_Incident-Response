# Loesung: Runbook Hohe API Error Rate

## Severity: SEV2 (Major - Kundenwirkung, aber kein Totalausfall)

## Voraussetzungen
- Zugang zu: Grafana, Kibana, Jaeger, kubectl, ArgoCD
- Rechte: Kubernetes read/exec, Grafana viewer, Kibana read
- Kontakte: Tom Richter (DevOps), Nina (Backend), Dr. Weber (bei Sicherheitsvorfaellen)

## Diagnose-Schritte

### Schritt 1: Alert verifizieren
```promql
rate(http_requests_total{status=~"5.."}[5m]) / rate(http_requests_total[5m]) * 100
```
Erwartetes Ergebnis: Wert > 5% bestaetigt den Alert

### Schritt 2: Auswirkung
- Betroffene Benutzer: Kibana → unique count auf user_id mit status >= 500
- Betroffene Services: Jaeger → Service Dependencies Map pruefen
- Business Impact: Auftragsverarbeitung gestoert, Umsatzverlust moeglich

### Schritt 3: Ursache eingrenzen
```kql
level: "ERROR" AND service: "production-api" | sort @timestamp desc
```
```promql
histogram_quantile(0.99, rate(http_request_duration_seconds_bucket[5m]))
```
Jaeger: Service "production-api", Operation "all", Fehler-Tags filtern

### Schritt 4: Sofortmassnahme
- Option A: Rollback auf letztes stabiles Deployment (ArgoCD)
- Option B: Horizontal Pod Autoscaler manuell hochskalieren
- Option C: Feature-Flag deaktivieren falls neues Feature betroffen

### Schritt 5: Verifizierung
```promql
rate(http_requests_total{status=~"5.."}[5m]) / rate(http_requests_total[5m]) * 100 < 1
```
5 Minuten beobachten, dann Alert als resolved markieren.
