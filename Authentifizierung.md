Im appconfig.js werden die folgenden Eigenschaften benutzt um sich bei OAuth Server zu authentifizieren.

`oauthUrl`
`InstanceId`
`clientId`
`webBaseUrl`
`applicationScope`

Die `clientId` und die `webBaseUrl` müssen im OAuth Server hinterlegt werden. Nur so kann der OAuth Server das Token an die korrekte `webBaseUrl` senden.

Bei erfolgreicher Token übergabe kann das Modul via `Query String Parameters` die Eigenschaften des Tokens auslesen. Diese werden schliesslich im `Local Storage` des Browsers mit folgenden keys gespeichert.
`CLX.LoginToken`
`CLX.RefreshToken`
`CLX.TokenExpire`

Bei jedem reload des Moduls wird geprüft, ob das Token im localStorage (CLX.LoginToken) zur `InstanceId` und zur `language` in der `appConfig.js` passt.

Ist die Prüfung ungleich muss eine Authorization durchgeführt werden.

***

`…/Authorization/{{InstanceId}}/Login?clientId={{clientId}}&redirectUrl={{webBaseUrl}}&culture_info={{lang}}&application_scope={{applicationScope}}`

***

`culture_info` wird gemäss HTML lang Eigenschaft gesetzt (Unterstützt wird `fr-CH` und `de-CH`). Ist keine HTML Eigenschaft `lang` verfügbar wird die Browser Sprache falls gültig benutzt (Default `de-CH`). Die Browsersprache kann überschrieben werden, wenn `showLanguageButton` in den `settings.js` auf true gesetzt wird.

Die `apiUrl` wird benutzt um nach erfolgreichem login mit dem Api Server zu kommunizieren.
