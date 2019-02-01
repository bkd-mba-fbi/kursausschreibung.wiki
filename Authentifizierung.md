Im appconfig.js werden die folgenden Eigenschaften benutzt um sich bei OAuth Server zu authentifizieren.

`oauthUrl`
`InstanceId`
`clientId`
`webBaseUrl`
`applicationScope`

Die `clientId` und die `webBaseUrl` müssen im OAuth Server hinterlegt werden. Nur so kann der OAuth Server das Token an die korrekte `webBaseUrl` senden.

Bei erfolgreicher Token übergabe kann das Modul via `Query String Parameters` die Eigenschaften des Tokens auslesen.

Die `apiUrl` wird beunutzt um nach erfolgreichem login mit dem Api Server zu kommunizieren.
