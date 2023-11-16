Das Fenster *Einstellungen* kann über den Menüpunkt *Datei > Einstellungen* oder über den Button ![Einstellungen Button](https://raw.githubusercontent.com/jannikbecker/leibit/master/Leibit.Client.WPF/Resources/Images/Light/settings.png) geöffnet werden.

# Tab "Allgemein"

[[img/settings_common.png]]

## Programmverhalten
Durch die Einstellungen in dieser Rubrik lässt sich auf das Verhalten des LeiBIT in bestimmten Situationen Einfluss nehmen.

- **Automatische Fertigmeldung:** Im realen Leben kann der Tf seinen Zug am Startbahnhof fertig melden. Der Zug wird in der Zugfahrtinformation dann braun hinterlegt. Da es in ESTWsim keine realen Lokführer gibt, kann die Fertigmeldung automatisch erfolgen. Dafür gibt es mehrere Möglichkeiten. Die Standardeinstellung lautet: *genau 2 Minuten vor Abfahrt*.
    - **deaktiviert:** Es erfolgt keine automatische Zugfertigmeldung.
    - **genau _ Minuten vor Abfahrt:** Die Zugnummer wird ab einer konfigurierbaren Anzahl von Minuten vor der planmäßigen Abfahrt im Startbahnhof grün hinterlegt und der Status *fertig* angezeigt.
    - **zufällig zwischen _ und _ Minuten vor Abfahrt:** Der Zugstatus *fertig* und die grüne Hinterlegung der Zugnummer geschehen zufallsgesteuert in einer konfigurierbaren Zeitspanne vor der planmäßigen Abfahrt des Zugen.
- **Verspätungsbegründung:** Zur besseren Nachvollziehbarkeit von Verspätungen müssen diese in der Realität begründet werden. Diese Funktion lässt sich im LeiBIT für ESTWsim an- oder ausschalten. Zusätzlich kann eine Plausibilitätsprüfung durchgeführt werden, die prüft, ob ein für die Verspätung als ursächlich angegebener Zug auch tatsächlich als Verursacher infrage kommt (Details siehe [[Verspätungsbegründung]]). Standard: aktiv ab 3 Verspätungsminuten mit Plausibilitätsprüfung.
- **Kompletten Zuglauf anzeigen:** Wenn aktiv, werden im Fenster [[Zuglauf]] die Betriebsstellen aller verbundenen Stellwerke angezeigt. Ist diese Option deaktiv, werden nur die Betriebsstellen im eigenen Stellbezirk (gemäß [[Aufschaltbereich]]) angezeigt. Standard: aktiv
- **Inaktive ESTW laden:** Stellwerke, von denen schon länger keine Daten mehr empfangen wurden, werden als inaktiv angesehen. Beim Laden von gespeicherten Spielständen können diese Stellwerke ausgelassen werden. Ist diese Option deaktiv, kann es zu Datenverlust kommen, da Züge, die sich zum Zeitpunkt des Speicherns in einem inaktiven Stellwerk befanden, nicht mehr geladen werden und die Zuglaufdaten somit verloren gehen. Standard: aktiv
- **ESTW inaktiv nach:** Gibt an, nach wie vielen Sekunden ein Stellwerk als inaktiv angesehen wird, wenn keine Daten mehr von diesem Stellwerk empfangen werden. Standard: 30 Sekunden
- **ZFI-Vorlaufzeit:** Vorlaufzeit für die [[Zugfahrtinformation (ZFI)]]. Standard: nicht konfiguriert
- **ZFI-Nachlaufzeit:** Nachlaufzeit für die [[Zugfahrtinformation (ZFI)]]. Standard: 5 Minuten

## Sonstiges
- **Pfad zu ESTWonline:** Hier ist der Ordner einzutragen, in dem die ESTWonline.exe für die Datenübertragung zum LeiBIT liegt. Dies ist **nicht** der Ordner *Kommunikation* der jeweiligen Simulation, sondern ein separater Ordner, in dem die ESTWonline.exe des Typ *Leibit* liegt. In diesem Ordner liegt i.d.R. auch eine Datei *ESTWsim_Liste.ini*.
- **Farbschema:** Das LeiBIT unterstützt neben dem standmäßig eingestellten hellen Farbschema auch ein dunkles Farbschema, bei dem sämtliche Farben in dunklen Farbtönen gehalten sind.
- **Farbe der Fenster:** Hier kann die Farbe für den Rahmen der Fenster festgelegt werden.
- **Updates:** Ist der Haken "Automatisch nach Updates suchen" gesetzt, prüft das LeiBIT bei jedem Programmstart, ob eine neuere Version verfügbar ist. Wenn dem so ist, wird dem Nutzer die Frage gestellt, ob die neue Version installiert werden soll. Ist der Haken "Updates automatisch installieren" gesetzt, erscheint die Frage nicht und neue Versionen werden immer sofort installiert. Weitere Informationen zum Updateprozess sind hier beschrieben: [[Installation von Updates]]
- **Zoom:** Mithilfe des Sliders können alle im LeiBIT angezeigten Elemente vergrößert oder verkleinert werden.

# Tab "Pfade"

[[img/settings_paths.png]]

In dieser Rubrik werden die Pfade zu den Installationsverzeichnissen der jeweiligen ESTWsim angegeben, d.h. der Ordner, in dem die estw_sim.exe liegt. Die Pfade können entweder manuell eingegeben werden oder durch Klick auf den ... Button in einem Dialog ausgewählt werden.

Die ESTW werden in alphabetischer Reihenfolge aufgelistet. Im Bereich "Filter" besteht die Möglichkeit, nach dem Namen des ESTW oder nach dem Bereich zu filtern. Wird nach dem Namen das ESTW gefiltert, werden alle Stellwerke angezeigt, deren Name den eingegeben Text enthält. Der Haken "Nur fehlende" bewirkt, dass nur Stellwerke angezeigt werden, für die aktuell noch kein Pfad hinterlegt ist.

Durch Klick auf den Button "Pfade ermitteln" können die Pfade automatisch ermittelt werden. Voraussetzung dafür ist eine ESTWsim Installation ab Version 7.0. Neu ermittelte Pfade werden grün hinterlegt.
