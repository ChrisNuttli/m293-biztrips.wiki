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

2. Als User möchte ich mich authentifizieren können, um Trips buchen und anbieten zu können.

Anforderungen:
- Nicht eingeloggte User sollen sich registrieren können.
- Nicht eingeloggte User sollen sich einloggen können.
- Eingeloggte User sollen sich ausloggen können.
- User sollen sich nur einmal pro email registrieren können.

- Das System muss email und passwort der User abspeichern können.
- Das System muss die angegebene email und passwort mit dem datenbankinhalt abgleichen können.
- Das System muss erkennen können, ob ein user eingeloggt ist.
- Das System muss eine UI für die Registrierung zur verfügung stellen.
- Das System muss eine UI für das Login zur Verfügung stellen.

3. Als User möchte ich eigene Trips erstellen, bearbeiten und entfernen können, damit andere User diese buchen können.

Anforderungen:
- Um Trips zu erstellen, bearbeiten oder entfernen, muss ein User eingeloggt sein.
- User können nur Trips die sie selbst erstellt haben bearbeiten und entfernen.
- Anbieter sollen Trips mehrmals an verschiedenen Datums durchführen lassen können.
- Trips ohne definierte Durchführungsdaten sollen als nicht verfügbar angezeigt werden.
- Wenn eine Tripdurchführung gebucht wird, soll diese nicht mehr für andere User zur Verfügung stehen.

- Das System muss die verschiedenen Durchführungen eines Trips abspeichern können.
- Das System muss Buchungen, anhand der gewählten Tripdurchführung auslesen können.
- Das System muss ein Interface zum Erfassen und Bearbeiten der Tripdaten zur Verfügung stellen.

1. Als User möchte ich Trips für mich und mein Team buchen können, damit ich weniger organisatorischen Aufwand habe.

Anforderungen:
- Um Trips zu buchen, muss ein User eingeloggt sein.
- Der User der die Buchung erstellt, soll andere Teammitglieder einladen können.
- User sollen Trips anhand der verfügbaren Durchführungen buchen können.
- User sollen die Trips an denen sie Teilnehmen in einer liste einsehen können.

- Das System muss Buchungen für Trips abspeichern können.
- Das System muss mehrere Teilnehmer pro Buchung abspeichern können.
- Das System muss eine Möglichkeit User zu authentifizieren zur Verfügung stellen.
- Das System muss eine UI für das buchunen von Trips zur Verfügung stellen.

5. Als User möchte ich die von mir gebuchten Trips stornieren können.

Anforderungen:
- Um Trips stornieren zu können, muss ein User eingeloggt sein.

- Das System muss eine möglichkeit User zu authentifizieren zur Verfügung stellen.
- Das System muss den User der die Buchung erstellt hat, identifizieren können.
- Das System muss eine UI für das Stornieren von Trips zur Verfügung stellen.