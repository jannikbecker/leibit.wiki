Das Fenster *Zugfahrtinformation* kann über den Menüpunkt *Fenster > Zugfahrtinformation (ZFI)* oder durch Klick auf den Button ![ZFI Button](https://raw.githubusercontent.com/jannikbecker/leibit/master/Leibit.Client.WPF/Resources/Images/Light/zfi.png) geöffnet werden.

[[img/zfi.png]]

In der Tabelle werden alle Züge angezeigt, die sich im Zulauf einer Betriebsstelle befinden. Die einzelnen Spalten zeigen die folgenden Informationen:

- **Btrst:** Kürzel der Betriebsstelle
- **Gattung:** Kürzel der Zuggattung (z.B. IC, RB)
- **ZN:** Zugnummer
- **Ankunft:** Planmäßige Ankunftszeit
- **Abfahrt:** Planmäßige Abfahrtszeit
- **&Delta; t an:** Voraussichtliche Verspätung des Zuges bei der Ankunft
- **vsl. an:** Voraussichtliche Ankunftszeit
- **&Delta; t ab:** Voraussichtliche Verspätung des Zuges bei der Abfahrt
- **vsl. ab:** Voraussichtliche Abfahrtszeit
- **Vsp:** Liegen für den Zug Verspätungsinformationen vor, wird in dieser Spalte ein "J" angezeigt. Ist für den Zug eine Verspätung zu begründen, wird ein "U" angezeigt.
- **öAno:** Wenn es für den Zug örtliche Anordnungen in dem jeweiligen Bahnhof gibt, wird ein "J" angezeigt.
- **Akt. Betriebsstelle:** Name der Betriebsstelle, in der der Zug sich aktuell befindet bzw. durch die er zuletzt durchgefahren ist
- **&Delta;t** Aktuelle Verspätung des Zuges.
- **Zugstatus:** Status des Zuges in Bezug auf die aktuelle Betriebsstelle (Erklärung der einzelnen Status s.u.)
- **Gleis:** Planmäßige Gleisnummer
- **Abw. Gleis:** Fährt ein Zug außerplanmäßig auf einem anderen Gleis, wird hier die tatsächliche Gleisnummer angezeigt.
- **Start:** Startbahnhof des Zuges
- **Ziel:** Zielbahnhof des Zuges

Die Spalten **&Delta;t an**, **&Delta;t ab** und **&Delta;t** werden abhängig von der jeweiligen Verspätung farbig hinterlegt.
- Ist der Zug mehr als 5 Minuten zu früh, wird die Spalte hellblau hinterlegt.
- Ist der Zug mehr als 5 Minuten zu spät, wird die Spalte gelb hinterlegt.
- Ist der Zug mehr als 10 Minuten zu spät, wird die Spalte rot hinterlegt.

Die angezeigten Betriebsstellen lassen sich im Fenster [[Aufschaltbereich]] festlegen. Es werden alle Züge angezeigt, die innerhalb der in den [[Einstellungen]] konfigurierten Vorlaufzeit die jeweilige Betriebsstelle erreichen werden. Ist keine Vorlaufzeit eingestellt, werden alle Züge angezeigt, die sich aktuell im Stellbereich der verbundenen Simulationen befinden.

Nach Verlassen der Betriebsstelle (Zugstatus "beendet") bleibt der Zug noch für die eingestelle Nachlaufzeit sichtbar. Züge mit unbegründeten Verspätungen bleiben sichtbar, bis die Verspätung begründet wurde.

Das Layout der Tabelle lässt sich konfigurieren (siehe [[Anpassen des Tabellenlayouts]]). Durch Doppelklick auf eine Zeile kann das [[Zuglauf]] Fenster geöffnet werden. Wird auf die Spalte *öAno* doppelt geklickt, öffnet sich das Fenster [[örtliche Anordnungen]]. Wenn eine unbegründete Verspätung vorliegt (Spalte *Vsp* = "U"), kann durch Doppelklick auf das "U" das Fenster [[Verspätungsbegründung]] geöffnet werden.

Per Rechtsklick öffnet sich ein Menü, das folgende Optionen bietet:

[[img/zfi_contextmenu.png]]

- **Neu:** Hier kann ein Zug manuell der ZFI hinzugefügt werden. Es öffnet sich ein Fenster, in der die Zugnummer eingegeben werden kann. Der Zug wird anschließend in der ZFI angezeigt, unabhängig von der eingestellen Vorlaufzeit. Er verschwindet aus der Ansicht, sobald er die jeweilige Betriebsstelle verlassen hat und die konfigurierte Nachlaufzeit verstrichen ist.

[[img/zn_dialog.png]]

- **Löschen:** Löscht eine Zeile aus der ZFI. Es werden nicht alle Zeilen des jeweiligen Zuges gelöscht, sondern nur die ausgewählte. Dies ist z.B. bei ausfallenden Zügen sinnvoll.
- **Vsl. Verspätung:** Öffnet den Dialog [[Voraussichtliche Verspätung]]. Hier kann für den gewählten Zug eine voraussichtliche Verspätung eingegeben werden. Voraussetzung ist, dass der Zug nicht in der gewählten Betriebsstelle endet und diese noch nicht verlassen hat.
- **Gleiswechsel:** Öffnet den Dialog [[Gleiswechsel]]. Dort kann ein Gleiswechsel für den gewählten Zug eingegeben werden. Der Zug darf die gewählte Betriebsstelle noch nicht erreicht haben. Diese Funktion steht für Abzweig- und Überleitstellen nicht zur Verfügung.
- **Zugstatus neu:** Öffnet das Fenster [[Zugstatus]]. Diese Funktion kann im Gegensatz zu *Zugstatus eingeben* immer aufgerufen werden, weil das Zugstatus-Fenster noch nicht vorgefüllt ist. So kann für beliebige Züge ein Zugstatus eingegeben werden.
- **Zugstatus eingeben:** Hier öffnet sich ebenfalls das Fenster [[Zugstatus]], das allerdings bereits mit dem ausgewählten Zug vorgefüllt ist. Der Zug muss dafür die Betriebsstelle, auf der das Menü aufgerufen wurde, bereits erreicht, aber noch nicht verlassen haben.
- **Zuglaufdaten:** Öffnet das Fenster [[Zuglauf]].
- **Örtliche Anweisungen:** Öffnet das Fenster [[örtliche Anordnungen]], sofern es für den gewählten Zug in der gewählten Betriebsstelle örtliche Anordnungen gibt.
- **Zugbildung:** Öffnet das Fenster [[Zugbildung]], sofern für den gewählten Zug Zugbildungsdaten vorhanden sind.
- **Verspätungsbegründung:** Falls es für den gewählten Zug unbegründete Verspätungen gibt, wird das Fenster [[Verspätungsbegründung]] geöffnet.
- **Erinnerungen:** Öffnet das Fenster [[Erinnerungen]]. Hier können für den ausgewählten Zug Erinnerungen zu bestimmten Zeiten eingestellt werden.
- **Drucken:** Möglichkeit, die ZFI-Tabelle auszudrucken.

# Zugstatus
Die Spalte *Zugstatus* kann folgende Status annehmen:

- **an:** Dieser Status tritt nur in Bahnhöfen oder Haltepunkten auf. Er besagt, dass der Zug sich gerade in dem angegeben Bahnhof befindet und bspw. am Bahnsteig steht. Bei Abzweig- und Überleitstellen kommt der Status *an* nicht vor.
- **ab:** Der Zug hat die angegebene Betriebsstelle verlassen bzw. ist dort durchgefahren und befindet sich nun auf der freien Strecke.
- **beendet:** Der Zug hat die aktuelle Betriebsstelle (Spalte *Btrst*) gerade durchfahren und befindet sich auf der freien Strecke. Weiterhin wechselt der Zugstatus nach Erreichen des Endbahnhofs direkt auf *beendet*. Nach Ablauf der Nachlaufzeit verschwindet die Zeile aus der Übersicht.
- **bereitgestellt:** Der Bediener hat die Möglichkeit, am Startbahnhof eine Zugbereitstellungsmeldung abzugeben. Dies kann durch die Kontextmenü-Aktionen *Zugstatus neu* oder *Zugstatus eingeben* (s.o.) gemacht werden.
- **vorbereitet:** Meldet ein Tf seinen Zug telefonisch beim Fdl fertig, so kann letzterer eine Zugvorbereitungsmeldung abgeben. Dies kann durch die Kontextmenü-Aktionen *Zugstatus neu* oder *Zugstatus eingeben* (s.o.) gemacht werden. Die Spalten *ZN* und *Akt. Betriebsstelle* werden dann grün hinterlegt.
- **fertig:** In der Realität kann ein Tf seinen Zug auch selbst über den Zugfunk fertig melden. In der Simulation kann diese Fertigmeldung automatisch erfolgen. Einige Minuten vor der planmäßigen Abfahrt wechselt der Zugstatus dann auf *fertig* und die Spalten *ZN* und *Akt. Betriebsstelle* werden grün hinterlegt. Diese Funktion kann in den [[Einstellungen]] konfiguriert werden. Der Zugstatus *fertig* tritt nur an Startbahnhöfen auf.