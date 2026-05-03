# SAP Support Szenarien – MM (Procure-to-Pay)

Dieses Projekt zeigt einfache SAP-MM-Support-Szenarien im Bereich Procure-to-Pay.  
Der Fokus liegt auf Ticket-Verständnis, Fehleranalyse und strukturierter Problemlösung.

Dieses Projekt basiert auf Selbststudium und dient als Nachweis für mein Verständnis von SAP-Support-Prozessen.



## Ziel des Projekts

Ziel ist es, typische Supportfälle im SAP-MM-Umfeld zu verstehen und strukturiert zu dokumentieren.

Dabei wird jedes Szenario nach folgendem Muster beschrieben:

1. Problem  
2. Mögliche Ursache  
3. Analyse  
4. Lösung / nächster Schritt  



## Prozessüberblick: Procure-to-Pay

Der Procure-to-Pay-Prozess beschreibt den Ablauf vom Einkauf bis zur Rechnungsprüfung.

Typische Schritte:

- Bedarf entsteht
- Bestellung wird erstellt
- Ware wird geliefert
- Wareneingang wird gebucht
- Rechnung wird geprüft und gebucht



## Szenario 1: Bestellung kann nicht erstellt werden

### Problem

Ein Benutzer kann keine Bestellung erstellen.  
Im System erscheint eine Fehlermeldung, dass eine Kontierung erforderlich ist.

### Mögliche Ursache

SAP benötigt Informationen darüber, wohin die Kosten der Bestellung gebucht werden sollen.

Beispiele:

- Kostenstelle
- Projekt
- Innenauftrag

### Analyse

Zuerst wird geprüft, ob in der Bestellung die Kontierung gepflegt wurde.  
Wenn diese Information fehlt, kann SAP die Bestellung nicht korrekt verarbeiten.

### Lösung / nächster Schritt

- Kontierungsfeld in der Bestellung prüfen
- Passende Kontierungsart auswählen
- Fehlende Kostenstelle oder Projektinformation ergänzen
- Falls die Einstellung systemseitig vorgegeben ist, an den SAP-MM-Berater eskalieren



## Szenario 2: Wareneingang aktualisiert den Bestand nicht

### Problem

Ein Benutzer bucht einen Wareneingang, aber der Lagerbestand wird nicht aktualisiert.

### Mögliche Ursache

- Falscher Lagerort
- Falsches Werk
- Buchungsfehler
- Material ist nicht korrekt gepflegt

### Analyse

Es wird geprüft, ob Werk, Lagerort und Material korrekt eingegeben wurden.  
Außerdem wird geprüft, ob die Buchung erfolgreich abgeschlossen wurde.

### Lösung / nächster Schritt

- Werk und Lagerort prüfen
- Materialnummer prüfen
- Buchungsbeleg kontrollieren
- Bei falscher Buchung Korrektur oder Storno prüfen
- Falls Stammdaten fehlen, an zuständige Person eskalieren

---

## Szenario 3: Rechnung stimmt nicht mit Bestellung überein

### Problem

Bei der Rechnungsprüfung stimmt der Rechnungsbetrag nicht mit der Bestellung überein.

### Mögliche Ursache

- Preisabweichung
- Mengenabweichung
- Falsche Bestellung
- Falsche Rechnung

### Analyse

Die Bestellung, der Wareneingang und die Rechnung werden miteinander verglichen.

### Lösung / nächster Schritt

- Bestellpreis prüfen
- Gelieferte Menge prüfen
- Rechnungsbetrag prüfen
- Abweichung dokumentieren
- Bei Bedarf Rücksprache mit Einkauf oder Buchhaltung halten

---

## Szenario 4: Materialstammdaten fehlen oder sind unvollständig

### Problem

Ein Benutzer kann ein Material nicht korrekt in einer Bestellung verwenden.

### Mögliche Ursache

- Materialstamm ist für das Werk nicht gepflegt
- Einkaufsdaten fehlen
- Lagerdaten fehlen
- Bewertung oder Buchhaltungsdaten fehlen

### Analyse

Es wird geprüft, ob das Material für das relevante Werk und den Lagerort gepflegt ist.

### Lösung / nächster Schritt

- Materialnummer prüfen
- Werk und Lagerort prüfen
- Fehlende Stammdaten identifizieren
- Zuständige Fachabteilung oder SAP-Berater informieren

---

## Szenario 5: Fehlende Steuerinformation bei Rechnungsbuchung

### Problem

Bei der Rechnungsbuchung erscheint eine Meldung, dass Steuerinformationen fehlen.

### Mögliche Ursache

- Steuerkennzeichen fehlt
- Lieferantendaten sind nicht vollständig
- Falsche Einstellungen in Bestellung oder Rechnung

### Analyse

Es wird geprüft, ob in Bestellung und Rechnung das richtige Steuerkennzeichen gepflegt wurde.

### Lösung / nächster Schritt

- Steuerkennzeichen prüfen
- Lieferantendaten prüfen
- Bestell- und Rechnungsdaten vergleichen
- Falls Systemeinstellung betroffen ist, an SAP-FI/MM-Berater eskalieren

---

## Verwendete Kenntnisse

- SAP MM Grundverständnis
- Procure-to-Pay Prozess
- Materialstamm
- Bestellung
- Wareneingang
- Rechnungsprüfung
- Incident- und Ticket-Handling
- Strukturierte Fehleranalyse

---

## Ticket-Handling Ansatz

Bei jedem Supportfall gehe ich nach diesem Prinzip vor:

1. Fehlermeldung genau lesen
2. Betroffenen Prozess verstehen
3. Eingaben und Stammdaten prüfen
4. Mögliche Ursache dokumentieren
5. Lösung testen oder an zuständige Person eskalieren
6. Ticket sauber dokumentieren

---

## Hinweis

Dieses Projekt basiert auf Selbststudium und dient zur Darstellung meines Verständnisses von SAP-MM-Support-Szenarien.
