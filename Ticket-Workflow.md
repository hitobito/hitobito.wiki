# Ticket Workflow 

Diese Wiki Page beschreibt den Workflow von Tickets innerhalb von hitobito.

Der Prozess besteht aus folgenden Schritten:

1. Konzeption
2. Refinement
3. Umsetzung
4. Review
5. Closing
6. Release

# Eingang der Anforderung
* Help-Tickets
* Github-Issue (Diskussion)
* Offerte
* Community-Meetings
* Bug-Reports
* Tech/Security-Issues


# Konzeption

Aus der Offerte werden vom PO/PL die entsprechenden Epics erstellt. Inhalt kann aus der Offerte übernommen werden. Weiter können Anforderungen von Kunden eine gute Grundlage bieten.
Falls bereits absehbar können einzelne kleinere Issues erstellt werden.
Diese Issues werden zum Epic verwiesen.

Template: tbd (Inhalt: Ziel, Tag: Epic)

Beispiel: https://github.com/hitobito/hitobito_die_mitte/issues/8

-> Lead PO, Support Dev welcher im Kundenkontakt ist

-> Outcome: **Epics**

# Refinement mit Kunde und Dev
Sobald die Epics definiert sind, wird mit dem Kunden ein Termin vereinbart, in welchem die Epics zusammen mit einem Entwickler besprochen werden.
Im Nachgang erfahren die Epics vom Entwickler ein erstes Refinement. Dabei erhalten sie detaillierte Tech-Specs und werden in "Mundgerechte" Issues heruntergebrochen.
Innerhalb des Refinement wird auch die Umsetzung festgehalten.

Template: https://github.com/hitobito/hitobito/blob/master/.github/ISSUE_TEMPLATE/feature.md

Siehe https://github.com/hitobito/hitobito/wiki/Definition-of-Ready

## Vorgehen bei Issues mit grossen Diskussionen
Zuweilen kommt es vor, dass bei einem Issue eine Diskussion entsteht über die beste Umsetzung, Fragen geklärt werden etc. Bei diesen Issues ist es jeweils sehr Aufwändig, die Entscheidungen nachzuvollziehen.
In solchen Fällen sollen ein "Folge-Issue" erstellt werden, welches die Entscheidungen zusammenfasst und übersichtlich aufbereitet.

-> Lead: Dev welcher im Kundenkontakt ist, für Rückfragen: PO

-> Outcome: **Issues**

# Sprint-Refinement

Dienstag Nachmittag

Development Backlog wird bis Freitag Abend priorisiert und der Refinemer zugewiesen.

Die Refined-Tickets werden nochmals auf ihre vollständigkeit überprüft und bei Bedarf werden noch die letzten Details ergänzt und das Issue in die Ready-Spalte gezogen.

Refiner ist dafür Verantwortlich die Tickets in die Ready-Spalte zu verschieben.

-> Outcome: **Issues Ready for Sprint**

# Umsetzung

Siehe https://github.com/hitobito/hitobito/wiki/Definition-of-Implemented

-> Lead: Dev

-> Outcome: **Pull Requests**

# Review
Siehe https://github.com/hitobito/hitobito/wiki/Definition-of-Done

-> Lead: Reviewer (4-Augen-Prinzip)

-> Outcome: **Review**

# Closing
Siehe https://github.com/hitobito/hitobito/wiki/Checklist-for-closing-Issue

-> Lead: Dev

-> Outcome: **Geschlossenes Issues**

# Release
Der produktive Release erfolgt in Absprache mit dem Kunden. Dies geschieht über den entsprechenden PO

-> Lead: PO, Umsetzung Wochenverantwortlicher

-> Outcome: **Produktiver Release**

![image](https://user-images.githubusercontent.com/17568539/154291104-a2cf0e20-ec9c-44df-beeb-d9e34e929bb2.png)


Source: Draw.io
https://app.diagrams.net/#G1dsbLjHx9boi5n0T91s8jVIfUX23UbmAw
