# Strukturbasierte Zugriffsrechte

## Karin ist Geschäftsleiter direkt im Dachverband
_technisch: layer_and_below_full inkl. contactData_
### Karin sieht: 
Karin hat vollen Zugriff auf ihrer Ebene und alle darunter liegenden Ebenen. Dadurch kann sie alle Personen im Dachverband, in Regionen und auf oberster Ebene der Ortsgruppen sehen und ändern. 
Nicht sichtbar und änderbar sind für sie alle Personen, die innerhalb einer Ortsgruppe, also in einer Untergruppe unter der Ortsgruppe, aufgehängt sind. 
Da Karin's Rolle als kontaktrelevant geführt ist (sog. ContactData-Flag, siehe unten), kann sie alle anderen Personen mit Kontaktrelevanz sehen, unabhängig von deren Position innerhalb der Struktur. 
 
### Karin sehen:  
Karin ist für alle anderen Personen mit Rechte innerhalb der Ebene des Dachverbands sichtbar. 
Auf Grund der kontaktrelevanz von Karin's Rolle ist sie ebenfalls für alle anderen kontaktrelevanten Rollen sichtbar. 

## Luca ist ein Mitglied in einem Gremium im Dachverband
_technisch: layer_full_
### Luca sieht: 
### Luca sehen:

## Maria hat eine einfache Rolle in der Region
_technisch: group_read_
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
