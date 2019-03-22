Das Modul wurde mit dem Ansatz Mobile First entwickelt. Es beinhaltet die 2 Komponenten Top-Navigation `100%` und Main `Grid 25% 50% 25%`. Es unterstützt 3 Breakpoints für Mobil, Tablet und Desktop . Hierzu hilft das CSS Framework (UIkit).

### Startseite (Suchen)

Komponenten | Daten/Funktion  | Mobil | Tablet | Desktop
----------- | -------------- | ----- | ------ | ------ 
Top Navigation | Daten von Events `AreaOfEducation` (Route) Sortierung alphabetisch aufsteigend | 100% fixed | 100% fixed| 100% fixed
Main links | Daten von Events `EventCategory` (Route) (aktuelle markierte FETT). Sortierung alphabetisch aufsteigend | More Navigation | 25% o. settings.js | 25% o. settings.js
Center | Alle Events gemäss Abhängigkeit: `AreaOfEducation > EventCategory` (Je nach Auswahl). Filter (Suche) Funktion > Sie filtert die untenstehende Tabelle der Events direkt oninput (Die Filterung wird alle Daten aus der Konfiguration der Events und der Details Anzeigen). Auch nicht sichtbare Details werden gefiltered. Die Anzeige der Felder pro Event in der Tabelle kann konfiguriert werden. Dabei sind das erste Feld und die Label immer FETT (seetings.json `eventListFields`). Der Anmeldestatus wird in seetings.js definiert. Klick auf Anlass wechselt die Route zum Detail des Event. | 100% | 75% | 50%
Main rechts | Konfigurierbarer Bereich -> Logo, Links auf andere URL (mit Logo), Legende Beschreibung der Anmeldestatus (konfigurierbar, mehrsprachig), Kontakte konfigurierbar, Konfigurierbare Timelines (Twitter) | Unterhalb Center 100% | Unterhalb Center 100% | 25%


**Event Status Definition seetings.js (Tooltip: Mehrsprachig zu jedem Status konfigurieren):**

`Green`	Event:
* AllowSubscriptionInternetByStatus = true
* TypeOfSubscription != 1 (nicht erlaubt)
* SubscriptionDateFrom, SubscriptionTimeFrom und SubscriptionDateTo, SubscriptionTimeTo now valid (From `null` wird Heute – 1 Tag als vergleichswert benutzt.)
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

### Detailbeschreibung (Anlass)

Details des Events werde wie folgt geladen.

* `GET Events/id`
* `GET EventTexts/` (CultureInfo “en-US” für “fr-CH”)
* `GET EventLocations/?EventId={{eventId}}`
* `GET Lessons/{{searchParams}} `(Aufruf mit Parameter "EventId")

Komponenten | Daten/Funktion  | Mobil | Tablet | Desktop
----------- | -------------- | ----- | ------ | ------ 
Top Navigation | Breadcrumb `AreaOfEducation > EventCategory`	| 100% fixed | 100% fixed | 100% fixed
Center | Die Anzeige Details der Felder pro Event kann konfiguriert werden. Dabei sind das erste Feld und die Label immer FETT. Felder mit leerem Inhalt nicht anzeigen. Seetings.js `eventDetailsFields` `ShowEventText: true/false`. Wenn ein Label kein Memo hat soll auch das Label nicht angezeigt werden. Eventtext werden gemäss Number aufsteigend angezeigt. Ab `450px` breite wird die Tabelle nur noch einspaltig Label über dem Inhalt. Button Zurück | 100% | Container 75% |	Container 50%
Main rechts | Konfigurierbarer Bereich -> Logo, Links auf andere URL (mit Logo), Legende Beschreibung der Anmeldestatus (konfigurierbar, mehrsprachig), Kontakte konfigurierbar, Konfigurierbare Timelines (Twitter, Facebook) | Unterhalb Center 100% |	Unterhalb Center 100% | Container 25%


***
**Definition EventText**

Es gibt immer 2 Objekte des EventText (pro AnlassId und CultureInfo). Die Number ist dabei die Beziehung zwischen Label und Memo. Der Type kennzeichnet «Label» oder «Memo». Im Value ist der effektive Wert.
***

**Lektionen (bsp. Darstellung):**

> * 27.03.2018 10:00 – 12:00
> * 25.04.2018 11:15 – 12:00
> * 26.04.2018 09:00 – 12:00

**Anmeldebutton:**
* Label mehrsprachig
* Tooltip Status
* `canDoSubscription` pro Status «deaktiviert» werden
* Fixed, bottom, center
* Action > Personendaten

**badgeFreeseats:**
* activ (bool)
* intervalSec int
* Funktionalität: Wenn «activ» true wird gemäss «intervalSec» GET Events/{id} abgefragt, wie viele Plätze noch frei sind. Die Anzeige erfolgt Top Left des Anmeldebutton.

