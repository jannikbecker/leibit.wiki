Das Fenster *Systemstatus* kann über den Menüpunkt *Fenster > Systemstatus* geöffnet werden.

[[img/systemstatus.png]]

# Geladene Stellwerke
Im Bereich *Geladene Stellwerke* werden alle Stellwerke angezeigt, deren Züge, Fahrplandaten etc. geladen wurden. Außerdem wird die Zeit angezeigt, die das Stellwerk gerade hat. Rechts daneben wird der Status des Stellwerks angezeigt. Es können drei verschiedene Status angezeigt werden:

- Der grüne Haken (![ESTW aktiv](https://raw.githubusercontent.com/jannikbecker/leibit/master/Leibit.Client.WPF/Resources/Images/ok.png)) zeigt an, dass regelmäßig Daten vom Stellwerk per ESTWonline empfangen werden.
- Ein grauer Haken (![ESTW ohne Fahrplan aktiv](https://raw.githubusercontent.com/jannikbecker/leibit/master/Leibit.Client.WPF/Resources/Images/ok_gray.png)) bedeutet, dass regelmäßig Daten vom Stellwerk per ESTWonline empfangen werden, aber in den [[Einstellungen]] kein Pfad zur Simulation hinterlegt ist. Damit kann die aktuelle Betriebsstelle zwar angezeigt werden, aber es liegen keine Fahrplandaten vor und es können keine Verspätungen berechnet werden.
- Das gelbe Warndreieck (![ESTW inaktiv](https://raw.githubusercontent.com/jannikbecker/leibit/master/Leibit.Client.WPF/Resources/Images/warning.png)) signalisiert, dass über einen längeren Zeitraum (in den [[Einstellungen]] konfigurierbar) keine Daten mehr von einem Stellwerk empfangen wurden.

# Züge
Der Bereich *Züge* ist nach dem Öffnen des Fensters zunächst zugeklappt und stellt alle Züge dar, die gerade in der Simulation vorhanden sind oder den Stellbereich in der letzten Zeit durchfahren haben. Wird dieser Bereich aufgeklappt, vergrößert sich das Fenster und eine tabellarische Übersicht der Züge wird sichtbar.

[[img/systemstatus_trains.png]]

- **ZN:** Zugnummer
- **Block:** Blocknummer des letzten Blocks, der dem Zug zugeordnet wurde
- **Letzte Btrst:** Die zu dem Block gehörige Betriebsstelle
- **Gleis:** Das zu dem Block gehörige Gleis
- **Richtung:** Fahrtrichtung, in die der Zug zuletzt fuhr
- **Stand:** Zeit, zu der der Zug zuletzt "gesehen" wurde
- **Aktionen:** Um die aktuellen Zuglaufdaten zu löschen, kann auf *Löschen* geklickt werden. Es werden alle Ist-Zeiten und Verspätungsinformationen zu dem jeweiligen Zug gelöscht. Dies geschieht nach 12 (Simulations-) Stunden automatisch, damit der Zug am nächsten Tag wieder einen neuen Zuglauf bekommt.

Das Layout der Tabelle lässt sich konfigurieren (siehe [[Anpassen des Tabellenlayouts]]). Eine Gruppierung ist hier jedoch nicht möglich. Durch Doppelklick auf eine Zeile kann das [[Zuglauf]] Fenster geöffnet werden.

Per Rechtsklick öffnet sich ein Menü, in dem die Möglichkeit besteht, die Tabelle auszudrucken.