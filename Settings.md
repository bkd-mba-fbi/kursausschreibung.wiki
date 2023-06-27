Im `settings.js` File können diverse Einstellungen zum verhalten des Moduls eingestellt werden.

***

* `initialListFilters` der Anlässe
  * Welche Veranstalter sollen angezeigt werden
  * Nach Kategorien
  * Nach Anlasslevel
  * Nach AnlassTyp
  * Nach Status
  * Nach EventCodes
* `itemsPerPage` Das Paging für die Anzahl Anlässe pro Seite ist konfigurierbar
* `eventList` `eventDetails` Für die Anlassliste/-details sind der Titel und die angezeigten Felder konfigurierbar
* `showBreadcrumbs` 
* `showEventText `Anlasstexte können ein- und ausgeblendet werden. Formatierungen aus Evento NG werden auch in HTML gleich dargestellt.
* `badgeFreeSeats` Anzahl freier Plätze als Batch einblendbar
  * `"subscriptionYellowDisable": false` Nach Ablauf der Anmeldefrist wird die Anzahl freier Plätze nicht mehr angezeigt
* `canDoSubscription` Bei welchem Status können Anmeldungen gemacht werden (z.B. `"red": true` heisst, es können Anmeldungen auf die Warteliste gemacht werden)
* `formFields` Pro EventTypeId > EventCategoryId können form Felder definiert werden. Falls keine Felder gemäss EventCategoryId vorhanden gibt es weiterhin das Fallback auf EventTypeId. Wenn dort auch keine vorhanden sind, dann wird weiterhin auf default weitergeleitet. Welche Felder der Personendaten angezeigt werden und welche Pflicht sind kann auch hier eingestellt werden. 
  * Bemerkung unter dem input Feld (bsp. Geburtsdatum darf nicht grösser Heute sein) `"showHint": true, "hintClassNames": "uk-text-meta"`
  * Zeigt placeholder im input Feld `"options": {"showPlaceholder": true}`
* `showLanguageButton` Die Möglichkeit zur Sprachumstellung in der Navigation kann ausgeschaltet werden
* `local` Das Modul ist zweisprachig (de-CH, fr-CH): die Texte sind frei übersetzbar
* `status-lamps` Das Ampelsystem für die Anmeldung auf publizierte Anlässe lässt sich individuell einstellen
* `logoLink` Ein Logo mit Link lässt sich im rechten Grid einblenden
* `showContact` Der Kontakt kann mit HTML konfiguriert werden
* `twitterHandle` Die Twitter-Timeline kann eingeblendet werden
* `displayRightSide` Die rechte Seite des Grid kann ausgeblendet werden (false). Die rechte Seite wird unterhalb der Kursliste angezeigt. Der Mittelteil übernimmt den rechten ¼.
* `eventCategoryDropdown` Die Navigation der Kategorien wird als Dropdown der «AreaOfEducation» angezeigt (auf Mobil Klick, sonst Hover). Der Mittelteil übernimmt den linken ¼.
* `sortEventList` Nach welcher Eigenschaft die Anlassliste sortiert wird
* `languageOfInstructionFilter` Wenn `true`, werden nur die Anlässe `languageOfInstruction` gemäss content Sprache angezeigt
* `personDefaultValue` Personenfelder, die nicht im Formular sind oder nicht benötigt werden, können mittels dieser Eigenschaft auf einen Standardwert eingestellt werden. Der `null` value wird im Personenmodell überschrieben. Bsp.: `{"CountryId": "CH"}`
* `headerOffset` Es kann ein Offset in Pixel eingestellt werden, damit bei einem sticky Header das Scrollen zu den Elementen wie auch der sticky Anmeldeprozess korrekt dargestellt werden.
* `showStartedEvents` `false` => Anlässe, bei denen das **Datum von** oder **Anmeldung bis** in der Vergangenheit liegt, werden nicht mehr angezeigt. `true` => Anlässe, bei denen das **Datum bis** in der Vergangenheit liegt, werden nicht mehr angezeigt.
* `subscriptionWithLoginURL` Sie können hier eine Basis Url angeben wo das gleiche Modul hinter einem Login integriert. Wenn nicht `null` wird in den Anlassdetails ein Button "Anmelden mit Login" angezeigt mit dem href auf die `subscriptionWithLoginURL` und allem was nach dem `#` in der Anlassdetail Url steht ergänzt + `/subscribe`
* `eventSubtitle` In dieser Konfiguration kann ein Zeichen (bsp. `>`) angegeben werden. Diese Zeichen führt dazu das aus dem Feld Anlassbezeichnung wenn das Zeichen vorkommt alles nach diesem Zeichen auf ein Untertitel geschrieben wird. Wurde entwickelt das Schulen z.B. den Kurs als ABGESAGT oder VERSCHOBEN markieren können
* `displayGrid` Standard ist eventlist Der eingestellte Wert wird im localStroage `listViewGrid` gespeichert > grid(true)/list(false)
* `howManyLessonsShow` Integer Grenzwert ab dem die Lektionen collapsed dargestellt werden. 
  
***