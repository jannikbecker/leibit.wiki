Das Fenster *Schicht-Bilanz* kann über den Menüpunkt *Fenster > Statistiken > Schicht-Bilanz* oder durch Klick auf den Button ![Statistik Button](https://raw.githubusercontent.com/jannikbecker/leibit/master/Leibit.Client.WPF/Resources/Images/Light/statistics.png) geöffnet werden.

[[img/historical_statistics.png]]

Die Schicht-Bilanz stellt einen Rückblick auf den gesamten bisherigen Spielverlauf dar. Im oberen Bereich des Fensters wird zunächst der Stellbereich ausgewählt, den man betrachten möchte. Daneben gibt es noch die Möglichkeit, die Ansicht nach Reisezügen oder Güterzügen zu filtern. Es werden alle Züge seit Spielbeginn in die Berechnungen einbezogen, maximal jedoch die letzten 12 Stunden. Die Ansicht besteht aus den vier Bereichen Kennzahlen, zeitlicher Verlauf, Züge mit größter Verspätung sowie Verspätungen je Betriebsstelle.

# Kennzahlen
Im oberen Bereich werden einige Kennzahlen dargestellt.
- Anzahl Züge: Gesamtzahl aller gefahrenen Züge seit Spielbeginn ($n$)
- Pünktlichkeit: Darstellung der Anzahl der Züge, die...
    - ... vor Plan unterwegs waren/sind ($n_{\text{vor Plan}}$, blau, Verspätung < -5 min)
    - ... pünktlich waren/sind ($n_{\text{pünktlich}}$, grün, Verspätung zwischen -5 und +5 min)
    - ... leicht verspätet waren/sind ($n_{\text{leicht verspätet}}$, gelb, Verspätung zwischen +6 und +10 min)
    - ... verspätet waren/sind ($n_{\text{verspätet}}$, rot, Verspätung > +10 min)

    Die Verspätung eines Zuges entspricht dabei seiner Ausgangsverspätung $V_{aus}$ (s.u.). Die genauen Anzahlen und Anteile können per Tooltip auf dem Diagramm angezeigt werden. Hinter dem Diagramm wird die Pünktlichkeitsquote angezeigt, die den Anteil der pünktlichen und vor Plan verkehrenden Züge an der Gesamtzahl der Züge angibt.

$$
\text{Pünktlichkeitsquote} = \frac{n_{\text{vor Plan}} + n_{\text{pünktlich}}}{n}
$$

- Verspätung ab-/aufgebaut und Verspätungsbilanz: Für jeden Zug wird die Verspätungsdifferenz $\Delta_{Zug}$ aus Ausgangsverspätung $V_{aus}$ und Eingangsverspätung $V_{ein}$ berechnet. Die Eingangsverspätung ist die Verspätung, mit der ein Zug in den Stellbereich eingefahren ist, d.h. die Ankunftsverspätung an der ersten Betriebsstelle innerhalb den gewählten Stellbereichs; bei beginnenden Zügen ist sie stets 0 oder die Ankunftsverspätung der Vorleistung. Die Ausgangsverspätung ist die Verspätung, mit der ein Zug den Stellbereich verlassen hat, d.h. die Abfahrtsverspätung der letzten Betriebsstelle, bevor der Zug den Stellbereich verlassen hat; bei endenden Zügen die Ankunftsverspätung am Zielbahnhof; bei Zügen, die aktuell noch im Stellbereich unterwegs sind, die aktuelle Verspätung. Die abgebaute Verspätung ist nun die Summe aller negativen $\Delta_{Zug}$, die aufgebaute Verspätung die Summe aller positiven $\Delta_{Zug}$. Die Verspätungsbilanz ist die Summe der $\Delta_{Zug}$ aller Züge. Sie gibt an, wie viele Verspätungsminuten insgesamt auf- bzw. abgebaut wurden.

$$
V_{ein} = \begin{cases}
0 & \text{falls Zug im Stellbereich beginnt und keine Vorleistung existiert}\\
\text{Ankunftsverspätung der Vorleistung} & \text{falls Zug im Stellbereich beginnt und Vorleistung existiert}\\
\text{Ankunftsverspätung an erster Betriebsstelle im Stellbereich} & \text{sonst}
\end{cases}
$$

$$
V_{aus} = \begin{cases}
\text{Abfahrtsverspätung an letzter Betriebsstelle im Stellbereich} & \text{falls Zug den Stellbereich verlassen hat}\\
\text{Ankunftsverspätung am Endbahnhof} & \text{falls Zug im Stellbereich endet}\\
\text{Aktuelle Verspätung} & \text{falls Zug noch im Stellbereich unterwegs}
\end{cases}
$$

$$
\Delta_{Zug} = \text{max}(0, V_{aus}) - \text{max}(0, V_{ein})
$$

$$
\text{Verspätungsbilanz} = \sum_{Züge} \Delta_{Zug}
$$

# Zeitlicher Verlauf
Der zeitliche Verlauf zeigt in Form eines Liniendiagramms der Verlauf von Zuganzahl, Gesamtverspätung sowie Pünktlichkeitsquote während der Simulationsdauer. Die einzelnen Linien können über die Checkboxen oberhalb des Diagramms ein- oder ausgeblendet werden. Die Skalierung kann zwischen 5 und 60 Minuten eingestellt werden und steuert die Zeiteinteilung des Diagramms; der Standardwert sind 15 Minuten.
- Anzahl Züge: Anzahl der Züge im Stellbereich in dem jeweiligen Zeitraum
- Gesamtverspätung: Summe aller Verspätungen in dem jeweiligen Zeitraum. Jeder Zug fließt dabei nur ein Mal in die Berechnung ein. Dazu wird pro Zug die Durchschnittsverspätung in dem betrachteten Zeitraum berechnet und die Durchschnittsverspätungen dann aufsummiert. Züge, die vor Plan unterwegs sind, fließen nicht in diese Zahl ein.
- Pünktlichkeit: Pünktlichkeitsquote in dem betrachteten Zeitraum (Anteil der pünktlichen und vor Plan verkehrenden Züge an der Gesamtzahl der Züge)

# Züge mit größter Verspätung
In der Tabelle werden die 10 Züge dargestellt, die innerhalb des Stellbereichs die größten Verspätungen angesammelt haben, d.h. die Züge mit den größten Werten für $\Delta_{Zug}$. Es werden folgende Daten angezeigt:
- Gattung: Zuggattung
- ZN: Zugnummer
- Vsp ank: Eingangsverspätung ($V_{ein}$)
- Vsp abg: Ausgangsverspätung ($V_{aus}$)
- &Delta;Vsp: Verspätungdifferenz ($\Delta_{Zug}$)
- Grund: Verspätungsbegründungen (falls vorhanden)

Per Doppelklick auf eine Zeile öffnet sich der [[Zuglauf]] des ausgewählten Zuges.

# Verspätung je Betriebsstelle
In dieser Tabelle werden alle Betriebsstellen aufgelistet, in denen Verspätung entstanden ist. Hinweis: Ist in den [[Einstellungen]] das Feature "Verspätungsbegründungen" deaktiviert, tauchen hier keine Daten auf. Es werden auch nur Verspätungen gezählt, die begründungspflichtig sind, also die eingestellte Mindestverspätung übersteigen.
- Kürzel: Kürzel der Betriebsstelle
- Name: Name der Betriebsstelle
- Vsp: Summe aller begründungspflichtigen Verspätungen, die in dieser Betriebsstelle entstanden sind

Bei einem Doppelklick auf eine Zeile wechselt die Ansicht zu einer Tabelle, die die einzelnen Züge auflistet, die in der gewählten Betriebsstelle Verspätung gemacht haben.

[[img/historical_statistics_station_details.png]]

- Gattung: Zuggattung
- ZN: Zugnummer
- Vsp Art: Gibt an, ob die Verspätung bei Ankunft oder Abfahrt in der Betriebsstelle entstanden ist
- Soll an: Planmäßige Ankunftszeit
- Ist an: Tatsächliche Ankunftszeit
- &Delta;t an: Ankunftsverspätung
- Soll ab: Planmäßige Abfahrtszeit
- Ist ab: Tatsächliche Abfahrtszeit
- &Delta;t ab: Abfahrtsverspätung
- Vsp: Entstandene Verspätung
- Grund: Verspätungsbegründung
- Verursacher: Verursachender Zug (falls vorhanden)

Ein Doppelklick auf eine Zeile öffnet auch hier den [[Zuglauf]] des gewählten Zuges. Über den Pfeil oben links kann wieder zurück zur Ansicht "Verspätung je Betriebsstelle" gewechselt werden.