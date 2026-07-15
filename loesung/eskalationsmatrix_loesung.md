# Loesung: Eskalationsmatrix

## Severity-Level

| Severity | Beschreibung | Beispiel | Reaktionszeit | Informiert |
|----------|-------------|----------|---------------|------------|
| SEV1 | Totalausfall, alle Kunden betroffen | Produktions-DB down, kein Auftrag moeglich | 5 Min | Alle + Lisa (CTO) |
| SEV2 | Teilausfall, Kundenwirkung | API Error Rate > 5%, einzelne Features gestoert | 15 Min | DevOps + Backend |
| SEV3 | Degradierung, minimale Wirkung | Erhoehte Latenz, ein Replica down | 1 Stunde | DevOps On-Call |
| SEV4 | Kosmetisch, keine Kundenwirkung | Logging-Pipeline verzoegert | Naechster Werktag | Ticket erstellen |

## On-Call Rotation

| Rolle | Primaer | Sekundaer | Erreichbarkeit |
|-------|---------|-----------|----------------|
| DevOps | Tom Richter | Markus (Trainee) | 24/7 Telefon |
| Backend | Nina | Rotation | Geschaeftszeiten + SEV1/2 |
| Management | Lisa Bergmann | Dr. Weber | SEV1 jederzeit |

## Eskalationspfad SEV1

```
Alert → DevOps On-Call (Tom) sofort
    → 5 Min: Backend On-Call (Nina) hinzuziehen
    → 15 Min: Lisa Bergmann informieren
    → 30 Min: War Room, alle verfuegbaren Engineers
    → 60 Min: Cloud-Provider Support-Ticket
```
