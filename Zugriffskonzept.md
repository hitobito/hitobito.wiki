# Strukturbasierte Zugriffsrechte

## Karin ist Geschäftsleiter direkt im Dachverband
_technisch: layer_and_below_full direkt in Dachverband, inkl. contactData_
### Karin sieht: 
Karin hat vollen Zugriff auf ihrer Ebene und alle darunter liegenden Ebenen. Dadurch kann sie alle Personen im Dachverband, in Regionen und auf oberster Ebene der Ortsgruppen sehen und ändern. 
Nicht sichtbar und änderbar sind für sie alle Personen, die innerhalb einer Ortsgruppe, also in einer Untergruppe unter der Ortsgruppe, aufgehängt sind. 
Da Karin's Rolle als kontaktrelevant geführt ist (sog. ContactData-Flag, siehe unten), kann sie alle anderen Personen mit Kontaktrelevanz sehen, unabhängig von deren Position innerhalb der Struktur. 
 
### Karin sehen:  
Karin ist für alle anderen Personen mit Rechte innerhalb der Ebene des Dachverbands sichtbar. 
Auf Grund der kontaktrelevanz von Karin's Rolle ist sie ebenfalls für alle anderen kontaktrelevanten Rollen sichtbar. 

## Luca ist ein Mitglied in einem Gremium im Dachverband
_technisch: group_read in Gremium ohne ContactData_
### Luca sieht: 
Luca sieht alle Mitglieder und Leitung innerhalb des Gremiums. Sonst sieht er niemanden ausserhalb des Gremiums. 
### Luca sehen:
Luca ist für Personen mit vollen Rechten (_layer_full_ oder _layer_and_below_full_) für die Dachverbandsebene sicht- und änderbar. Zusätzlich kann die Leitung innerhalb seines Gremiums seine Daten einsehen und ändern (_group_full_). Seine Kollegen mit gleicher Rolle im Gremium sehen seine Daten, können diese aber nicht ändern (_group_read_)

## Maria hat eine einfache Rolle in der Region
_technisch: group_read inkl. ContactData_
### Maria sieht
### Maria sehen

## Petra leitet ein Gremium in der Region
_technisch: layer_read_
### Petra sieht: 
### Petra sehen

## Anna leitet eine Ortsgruppe
_technisch: layer_full_
### Anna sieht
### Anna sehen

## Franz leitet eine Einheit innerhalb einer Ortsgruppe
_technisch: layer_read_
### Franz sieht
### Franz sehen

## Jonas ist Mitglied innerhalb einer Gruppe in der Ortsgruppe
_technisch: none_
### Jonas sieht
### Jonas sehen

# Kumulierung von Rollen innerhalb der Struktur


# Rechte in Anlässen (Lagern, Kursen)

# Spezialfall Contact_Data
