# User Stories

1. Als User möchte ich Trips die zum Angebot stehen anhand von relevanten Eckdaten filtern können, damit ich effizienter einen geeigneten Trip auswählen kann.
2. Als User möchte ich mich authentifizieren können, um Trips buchen und anbieten zu können.
3. Als User möchte ich Trips erstellen, bearbeiten und löschen können, damit andere User diese buchen können.
4. Als User möchte ich Trips für mich und mein Team buchen können, damit ich weniger organisatorischen Aufwand habe.
5. Als User möchte ich die von mir gebuchten Trips stornieren können.

## Anforderungsdetails

1. Als User möchte ich Trips die zum Angebot stehen anhand von relevanten Eckdaten filtern können, damit ich effizienter einen geeigneten Trip auswählen kann.

Anforderungen:
- User sollen mehrere Filter gleichzeitig anwenden können.
- User sollen die folgenden Daten zur Filterung setzen können:
  - Start- und Enddatum
  - Teilnehmermenge (Min & Max)
  - Preisbereich

- Das System muss die relevanten Eckdaten abspeichern können.
- Das System muss die verfügbaren Trips unter Berücksichtigung der angegebenen Filter auslesen können.
- Das System muss eine geeignete UI zur Setzung der gewünsten Filter bereitstellen.

2. Als User möchte ich Trips für mich und mein Team buchen können, damit ich weniger organisatorischen Aufwand habe.

Anforderungen:
- Um Trips zu buchen, muss ein User seine Kontaktdaten abgeben.
- Der User soll während der Buchung angeben können, wie viele Teilnehmer beim Trip dabei sind.

- Das System muss Buchungen für Trips abspeichern können.
- Das System muss mehrere Teilnehmer pro Buchung abspeichern können.
- Das System muss eine UI für das Buchen von Trips zur Verfügung stellen.

3. Als User möchte ich meetings die auf Trips durchgeführt werden einplanen können.

Anforderungen:
- Die Meetings werden beim Buchungsprozess angegeben.
- Für ein Meeting muss ein Hotel, die Anzahl der Teilnehmer und ein Zeitpunkt angegeben werden.
- Die verfügbaren Hotels und deren verfügbaren Terminzeiten sollen anhand des gewählten Trips zur Auswahl stehen.

- Das System muss die verfügbaren Hotels anhand des Trips auslesen können.
- Das System muss pro die möglichen hotels zu den Trips abspeichern können.
- Das Systen muss die gebuchten terminzeiten der Hotels abspeichern können.