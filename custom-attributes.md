## Zustätzliche Personenattribute:

Folgende Angaben brauchen wir pro Personenattribut:

### [Bezeichung des Attributes]
 
* **Darstellung**: Einzeiliges Textfeld / Mehrzeiliges Textfeld (wie viele Zeilen) / Radio-Buttons / Dropdown
* **Validierungsregeln**: Text / nur Zahl / Maximallänge? / E-Mailadresse?
* **Besonderheiten?**: ?
* **Wo Berücksichtigen?:**
  * CSV Adressliste: Ja / Nein (Normale Adressliste)
  * CSV Export _Alle Angaben_: Ja / Nein (Empfehlung: Immer Ja)
  * CSV Export bei Abos: Ja/Nein (Nur aufnehmen, falls dies Info im Zusammenhang mit Newsletterversänden Sinn macht)
  * JSON API Index: Ja / Nein (Schnittstelle Auflistung von Personen, braucht es dort das Attribut?)
  * JSON API Index: Ja / Nein (Schnittstelle Detailinformation einer Personen, braucht es dort das Attribut? Empfehlung Ja)
  * Auffindbarkeit in Volltextsuche: Ja / Nein (Soll das Attribut berücksichtig werden, wenn ich die Volltextsuche oben rechts benutze?)

Template für copy&paste:
 
    ### Bezeichnung
    * **Darstellung**: Einzeiliges Textfeld / Mehrzeiliges Textfeld (wie viele Zeilen) / Radio-Buttons / Dropdown
    * **Validierungsregeln**: Text / nur Zahl / Maximallänge? / E-Mailadresse?
    * **Besonderheiten?**: ?
    * **Wo Berücksichtigen?:**
      * CSV Adressliste: Ja / Nein (Normale Adressliste)
      * CSV Export _Alle Angaben_: Ja / Nein (Empfehlung: Immer Ja)
      * CSV Export bei Abos: Ja/Nein (Nur aufnehmen, falls dies Info im Zusammenhang mit Newsletterversänden Sinn macht)
      * JSON API Index: Ja / Nein (Schnittstelle Auflistung von Personen, braucht es dort das Attribut?)
      * JSON API Index: Ja / Nein (Schnittstelle Detailinformation einer Personen, braucht es dort das Attribut? Empfehlung Ja)
      * Auffindbarkeit in Volltextsuche: Ja / Nein (Soll das Attribut berücksichtig werden, wenn ich die Volltextsuche oben rechts benutze?)

If an attribute is a relation to another model it should be treated as a feature not an attribute.