_Was heisst kursauschreibung und wie funktioniert es?_

Kursausschreibung ist ein Javascript Modul, dass über die Rest API von [CLX.Evento](https://www.swisslearninghub.com/produkte/evento/) Anmeldungen an Anlass die im public Scope ermöglicht.

# DOKUMENTATION

## Voraussetzungen
* [CLX.Evento](https://www.swisslearninghub.com/produkte/evento/) ist in einer Version verfügbar die den Public Scope unterstützt.
* OAuth und Rest API sind vom Client der das Modul ausführt erreichbar.
* `clientId` und `webBaseUrl` wurden im OAuth konfiguriert.

## Responsive

* Entwickelt nach dem Ansatz "Mobile First"
* 3 Breakpoints > Smartphone, Tablet und Desktop
* CSS Framework [UIkit](https://getuikit.com/)

## Authentifizierung

Im appconfig.js werden die folgenden Eigenschaften benutzt um sich bei OAuth Server zu authentifizieren.

`oauthUrl`
`InstanceId`
`clientId`
`webBaseUrl`
`applicationScope`

Die `clientId` und die `webBaseUrl` müssen im OAuth Server hinterlegt werden. Nur so kann der OAuth Server das Token an die korrekte `webBaseUrl` senden.

Bei erfolgreicher Token übergabe kann das Modul via `Query String Parameters` die Eigenschaften des Tokens auslesen.

Die `apiUrl` wird beunutzt um nach erfolgreichem login mit dem Api Server zu kommunizieren.
