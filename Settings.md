Im `settings.js` File können diverse Einstellungen zum verhalten des Moduls eingestellt werden.

***

* `initialListFilters` der Anlässe
  * Welche Veranstalter sollen angezeigt werden
  * Nach Kategorien
  * Nach Anlasslevel
  * Nach AnlassTyp
  * Nach Status
* `showStartedEvents` Laufende Anlässe können angezeigt werden
* `itemsPerPage` Das Paging für die Anzahl Anlässe pro Seite ist konfigurierbar
* `eventList` `eventDetails` Für die Anlassliste/-details sind der Titel und die angezeigten Felder konfigurierbar
* `showBreadcrumbs` 
* `showEventText `Anlasstexte können ein- und ausgeblendet werden. Formatierungen aus Evento NG werden auch in HTML gleich dargestellt
* `badgeFreeSeats` Batch einblendbar Anzahl Freiplätze
* `canDoSubscription` Bei welchem Status können Anmeldungen gemacht werden (z.B. `"red": true` heisst es können Anmeldungen auf die Warteliste gemacht werden). 
* `formFields` Pro «Anlasstyp» kann gesteuert werden welche Personendaten Felder angezeigt werden und welche Pflicht sind
* `showLanguageButton` Die Sprache der Navigation kann ausgeschaltet werden
* `local` Das Modul ist zweisprachig (de-CH, fr-CH): die Texte sind frei übersetzbar
* `status-lamps` Das Ampelsystem für die Anmeldung auf publizierte Anlässe lässt sich individuell einstellen
* `logoLink` Ein Logo mit Link lässt sich im rechten Grid einblenden
* `showContact` Kontakt Card kann eigens mit HTML konfiguriert werden
* `twitterHandle` Die Twitter Timeline kann eingeblendet werden
* `displayRightSide` Rechte Seite des Grid wird vollkommen ausgeblendet (false). Rechteseite wird unterhalb Kursliste angezeigt. Der Center Teil übernimmt den rechten ¼.s
* `eventCategoryDropdown` Die Navigation der Kategorien wird als Dropdown der «AreaOfEducation» angezeigt (Mobil klick sonst Hover). Der Center Teil übernimmt den linken ¼
* `sortEventList` nach welcher Eigenschaft die die Anlassliste sortiert wird
* `languageOfInstructionFilter` Wenn `true` werden nur die Anlässe `languageOfInstruction` gemäss content Sprache angezeigt
* `personDefaultValue` Personenfelder die nicht in Form sind oder nicht benötigt werden, können mittels dieser Eigenschaft auf einen Standardwert einstellen. Es wird der `null` value in Personenmodell überschrieben. bsp. `{"CountryId": "CH"}`
* `headerOffset` Kann ein Offset in Pixel eingestellt werden, damit wenn ein Header sticky ist, dass scrollen zu den Elementen wie auch der sticky Anmeldeprozess immer korrekt dargestellt wird.
* `showStartedEvents` Default `false` => Events die das **Datum Von** in der Vergangeheit liegt werden nicht mehr angezeigt. `true` => Events die das **Datum Bis** in der Vergangeheit liegt werden nicht mehr angezeigt.
***
