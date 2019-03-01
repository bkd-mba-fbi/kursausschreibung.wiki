Das Modul wurde mit dem Ansatz Mobile First entwickelt. Es beinhaltet die 2 Komponenten Top-Navigation `100%` und Main `Grid 25% 50% 25%`. Es unterstützt 3 Breakpoints für Mobil, Tablet und Desktop . Hierzu hilft das CSS Framework (UIkit).

### Startseite (Suchen)

Komponenten | Daten/Funktion  | Mobil | Tablet | Desktop
----------- | -------------- | ----- | ------ | ------ 
Top Navigation | Daten von Events «AreaOfEducation» (Route) Sortierung alphabetisch aufsteigend | 100% fixed | 100% fixed| 100% fixed
Main links | Daten von Events «EventCategory» (Route) (aktuelle markierte FETT). Sortierung alphabetisch aufsteigend | More Navigation | 25% o. settings.js | 25% o. settings.js
Center | Alle Events gemäss Abhängigkeit: AreaOfEducation > EventCategory (Je nach Auswahl). Filter (Suche) Funktion > Sie filtert die untenstehende Tabelle der Events direkt oninput (Die Filterung wird alle Daten aus der Konfiguration der Events und der Details Anzeigen). Auch nicht sichtbare Details werden gefiltered. Die Anzeige der Felder pro Event in der Tabelle kann konfiguriert werden. Dabei sind das erste Feld und die Label immer FETT (seetings.json eventListFields). Der Anmeldestatus wird in seetings.js definiert. Klick auf Anlass wechselt die Route zum Detail des Event. | 100% | 75% | 50%
Main rechts | Konfigurierbarer Bereich -> Logo, Links auf andere URL (mit Logo), Legende Beschreibung der Anmeldestatus (konfigurierbar, mehrsprachig), Kontakte konfigurierbar, Konfigurierbare Timelines (Twitter) | Unterhalb Center 100% | Unterhalb Center 100% | 25%


**Event Status Definition seetings.js (Tooltip: Mehrsprachig zu jedem Status konfigurieren):**

`Green`	Event:
* AllowSubscriptionInternetByStatus = true
* TypeOfSubscription != 1 (nicht erlaubt)
* SubscriptionDateFrom, SubscriptionTimeFrom und SubscriptionDateTo, SubscriptionTimeTo now valid (From leer wird Heute – 1 Tag als vergleichswert benutzts)
* FreeSeats > 0

`Yellow` Event:
* AllowSubscriptionInternetByStatus = true
* TypeOfSubscription != 1 (nicht erlaubt)
* SubscriptionDateFrom, SubscriptionTimeFrom und SubscriptionDateTo, SubscriptionTimeTo now not valid

`Red` Event:
* AllowSubscriptionInternetByStatus = true
* TypeOfSubscription != 1(nicht erlaubt)
* FreeSeats = 0

`Orange` Wenn Green, Yellow und Red nicht zutreffen dann ist der Status Orange.
