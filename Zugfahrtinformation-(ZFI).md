Das Fenster *Zugfahrtinformation* kann über den Menüpunkt *Fenster > Zugfahrtinformation (ZFI)* oder durch Klick auf den Button ![ZFI Button](https://raw.githubusercontent.com/jannikbecker/leibit/master/Leibit.Client.WPF/Resources/Images/zfi.png) geöffnet werden.

[[img/zfi.png]]

In der Tabelle werden alle Züge angezeigt, die sich im Zulauf einer Betriebsstelle befinden. Die einzelnen Spalten zeigen die folgenden Informationen:

- **Btrst:** Kürzel der Betriebsstelle
- **Gattung:** Kürzel der Zuggattung (z.B. IC, RB)
- **ZN:** Zugnummer
- **Ankunft:** Planmäßige Ankunftszeit
- **Abfahrt:** Planmäßige Abfahrtszeit
- **+/-:** Aktuelle Verspätung des Zuges.
    - Ist der Zug mehr als 5 Minuten zu früh, wird diese Spalte hellblau hinterlegt.
    - Ist der Zug mehr als 5 Minuten zu spät, wird diese Spalte gelb hinterlegt.
    - Ist der Zug mehr als 10 Minuten zu spät, wird diese Spalte rot hinterlegt.
- **vsl. an:** Voraussichtliche Ankunftszeit
- **vsl. ab:** Voraussichtliche Abfahrtszeit
- **Vsp:** Liegen für den Zug Verspätungsinformationen vor, wird in dieser Spalte ein "J" angezeigt. Ist für den Zug eine Verspätung zu begründen, wird ein "U" angezeigt.
- **öAno:** Wenn es für den Zug örtliche Anordnungen in dem jeweiligen Bahnhof gibt, wird ein "J" angezeigt.
- **Akt. Betriebsstelle:** Name der Betriebsstelle, in der der Zug sich aktuell befindet bzw. durch die er zuletzt durchgefahren ist
- **Zugstatus:** Status des Zuges in Bezug auf die aktuelle Betriebsstelle (Erklärung der einzelnen Status s.u.)
- **Gleis:** Planmäßige Gleisnummer
- **Abw. Gleis:** Fährt ein Zug außerplanmäßig auf einem anderen Gleis, wird hier die tatsächliche Gleisnummer angezeigt.
- **Start:** Startbahnhof des Zuges
- **Ziel:** Zielbahnhof des Zuges

Die angezeigten Betriebsstellen lassen sich im Fenster [[Aufschaltbereich]] festlegen. Es werden alle Züge angezeigt, die sich aktuell im Stellbereich der eigenen oder einer verbundenen Simulation befinden und die jeweilige Betriebsstelle noch nicht durchfahren haben. Ein Zug verschwindet aus der Übersicht, sobald er die nächste Betriebsstelle erreicht hat oder den Stellbereich verlassen hat.

Das Layout der Tabelle lässt sich konfigurieren (siehe [[Anpassen des Tabellenlayouts]]). Durch Doppelklick auf eine Zeile kann das [[Zuglauf]] Fenster geöffnet werden. Wird auf die Spalte *öAno* doppelt geklickt, öffnet sich das Fenster [[örtliche Anordnungen]]. Wenn eine unbegründete Verspätung vorliegt (Spalte *Vsp* = "U"), kann durch Doppelklick auf das "U" das Fenster [[Verspätungsbegründung]] geöffnet werden.

Per Rechtsklick öffnet sich ein Menü, das folgende Optionen bietet:

[[img/zfi_contextmenu.png]]

- **Vsl. Verspätung:** Öffnet den Dialog [[Voraussichtliche Verspätung]]. Hier kann für den gewählten Zug eine voraussichtliche Verspätung eingegeben werden. Voraussetzung ist, dass der Zug nicht in der gewählten Betriebsstelle endet und diese noch nicht verlassen hat.
- **Gleiswechsel:** Öffnet den Dialog [[Gleiswechsel]]. Dort kann ein Gleiswechsel für den gewählten Zug eingegeben werden. Der Zug darf die gewählte Betriebsstelle noch nicht erreicht haben. Diese Funktion steht für Abzweig- und Überleitstellen nicht zur Verfügung.
- **Zuglaufdaten:** Öffnet das Fenster [[Zuglauf]].
- **Örtliche Anweisungen:** Öffnet das Fenster [[örtliche Anordnungen]], sofern es für den gewählten Zug in der gewählten Betriebsstelle örtliche Anordnungen gibt.
- **Verspätungsbegründung:** Falls es für den gewählten Zug unbegründete Verspätungen gibt, wird das Fenster [[Verspätungsbegründung]] geöffnet.

# Zugstatus
Die Spalte *Zugstatus* kann insgesamt vier verschiedene Status annehmen:

- **an:** Dieser Status tritt nur in Bahnhöfen oder Haltepunkten auf. Er besagt, dass der Zug sich gerade in dem angegeben Bahnhof befindet und bspw. am Bahnsteig steht. Bei Abzweig- und Überleitstellen kommt der Status *an* nicht vor.
- **fertig:** Wie beim Status *an* befindet sich der Zug in einem Bahnhof. In der Realität kann ein Tf seinen Zug am Startbahnhof fertig melden. In der Simulation kann diese Fertigmeldung automatisch erfolgen. Ab einer bestimmten Anzahl von Minuten vor der planmäßigen Abfahrt wechselt der Zugstatus dann auf *fertig* und die Spalten *ZN*, *Akt. Betriebsstelle* und werden grün hinterlegt. Diese Funktion kann in den [[Einstellungen]] aktiviert oder ausgeschaltet werden. Dort kann außerdem die Anzahl von Minuten festgelegt werden, ab der der Zugstatus auf *fertig* wechselt. Der Zugstatus *fertig* tritt nur an Startbahnhöfen auf.
- **ab:** Der Zug hat die angegebene Betriebsstelle verlassen bzw. ist dort durchgefahren und befindet sich nun auf der freien Strecke.
- **beendet:** Der Zug hat die aktuelle Betriebsstelle (Spalte *Btrst*) gerade durchfahren und befindet sich auf der freien Strecke. Sobald der Zug den nächsten Bahnhof erreicht hat, verschwindet die Zeile aus der Übersicht.