Das Fenster *Live-Statistik* kann über den Menüpunkt *Fenster > Statistiken > Live-Statistik* oder durch Klick auf den Button ![Statistik Button](https://raw.githubusercontent.com/jannikbecker/leibit/master/Leibit.Client.WPF/Resources/Images/Light/statistics.png) geöffnet werden.

[[img/current_statistics.png]]

Die Live-Statistik gibt einen Überblick über das aktuelle Betriebsgeschehen im Stellbereich, der über die Drop-Down-Liste "ESTW" ausgewählt wird. Die Ansicht gliedert sich in 3 Bereiche:
- Züge im Stellbereich: Hier werden alle Züge, die sich aktuell im gewählten Stellbereich befinden, berücksichtigt.
- Reisezüge: Für die Zahlen in diesem Bereich werden nur Züge berücksichtigt, deren Zuggattung ein Reisezug ist (z.B. ICE, RE, S).
- Güterzüge: Züge, deren Zuggattung kein Reisezug ist, fallen in diese Kategorie (z.B. CB, KC, Lr).

Für jede dieser 3 Kategorien werden folgende Zahlen angezeigt:
- Anzahl Züge: Anzahl aller Züge, die sich aktuell im Stellbereich befinden ($n$)
- Gesamtverspätung: Summe der Verspätungen aller Züge. Züge, die vor Plan unterwegs sind, fließen nicht in diese Zahl ein.

$$
\text{Gesamtverspätung} = \sum_{Züge} \text{max}(0, V_{Zug})
$$

- Pünktlichkeit: Darstellung der Anzahl der Züge, die...
    - ... vor Plan unterwegs sind ($n_{\text{vor Plan}}$, blau, Verspätung < -5 min)
    - ... pünktlich sind ($n_{\text{pünktlich}}$, grün, Verspätung zwischen -5 und +5 min)
    - ... leicht verspätet sind ($n_{\text{leicht verspätet}}$, gelb, Verspätung zwischen +6 und +10 min)
    - ... verspätet sind ($n_{\text{verspätet}}$, rot, Verspätung > +10 min)

    Die genauen Anzahlen und Anteile können per Tooltip auf dem Diagramm angezeigt werden. Hinter dem Diagramm wird die Pünktlichkeitsquote angezeigt, die den Anteil der pünktlichen und vor Plan verkehrenden Züge an der Gesamtzahl der Züge angibt.

$$
\text{Pünktlichkeitsquote} = \frac{n_{\text{vor Plan}} + n_{\text{pünktlich}}}{n}
$$

- Größte Verspätung: Hier wird der Zug mit der aktuell größten Verspätung angezeigt. Durch einen Klick auf die Zugnummer öffnet sich der [[Zuglauf]].