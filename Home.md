Um das SDK mit der ImmobilienScout24-API zu nutzen, benötigt man die Berechtigung von ImmobilienScout24 in Form eines Key (Benutzer) und Secret (Passwort). Diese Berechtigung kann man kostenlos auf der Website des [ImmobilienScout24 Development Center](http://developer.immobilienscout24.de/rest-api/rest-api-zugang/) beantragen.

Die API-[Registrierung](http://rest.immobilienscout24.de/restapi/security/registration) von ImmobilienScout24 bietet zwei Szenarien, die mit unterschiedlichen Berechtigungen verknüpft sind. Falls Sie eine Fehlermeldung "403 Acccess Denied" sehen, dann fehlt eine Berechtigung. Senden Sie dann bitte eine E-Mail an restapi@immobilienscout24.de mit Ihrem oAuthKey und den API-Reuqest, der die Fehlermeldung erzeugt hat.

Berechtigung "IS24-Komplettbestand":
- Erlaubt eine Suche über allen Objekten bei Immobilienscout24. Man bekommt aber keine Expose-Berechtigung. Diese kann über dieses [Formular](http://developer.immobilienscout24.de/rest-api/melde-dein-projekt-bei-uns-an) beantragt werden.

Berechtigung "Objekte eines bestimmten Anbieters/Börse":
- Erlaubt eine Suche im Objektbestand eines bestimmten Anbieters oder eine Börse. Expose-Berechtigung ist enthalten. Voraussetzung ist, dass der Anbieter über oAuth deine Applikation den Zugriff auf seine Objekte erlaubt. (Diese Abfrage funktioniert nicht, wenn der Anbieter das Produkt "Basis-Account" hat).
- Erlaubt das Auslesen aller Objekten eines Anbieters (GET REALESTATE). Das Hochladen von Objekten zu ImmobilienScout24 bedarf eine extra Berechtigung die über restapi@immobilienscout24.de beantragt werden kann. Für diesen Usecase erstellen wir zuerst einen Sandbox-Zugang, damit man in einer Testumgebung Objekte anlegen und veräffentlichen kann. Auch dieser Zugang kann über die genannte E-Mailadresse angefragt werden.

## Dokumentation

**[Einführung](https://github.com/Immocaster/php-sdk/wiki/Einführung)**

In der Einführung werden grundlegende Einstellungen erklärt, die für die Nutzung des SDK nötig sind. Z.b. erfahren Sie wie man sich mit der Applikation verbindet, oder man eine Applikation zertifiziert um auf seine eignen Objekte zugreifen zu können.

**[Listen und Regionen](https://github.com/Immocaster/php-sdk/wiki/Listen-und-Regionen)**

Dieser Bereich zeigt Möglichkeiten auf komplette Listen zuzugreifen. Das heißt es werden die Hauptinfos zu einer bestimmten Suche (z.B. nach einer Region) zurückgeliefert.

**[Objekte (Exposes)](https://github.com/Immocaster/php-sdk/wiki/Objekte)**

Das Kapitel Objekte zeigt wie man alle Informationen oder auch Mediendaten zu einem einzelnen Objekt (Expose) erhält.

**[Anbieter](https://github.com/Immocaster/php-sdk/wiki/Anbieter)**

Methoden um Informationen rund um den Makler auszulesen finden Sie hier.

**[Objekte exportieren](https://github.com/Immocaster/php-sdk/wiki/Objekte-exportieren)**

Wie man Objekte direkt zu ImmoblienScout24 exportiert erfahren Sie hier. Außerdem werden Methoden zum Aktivieren und Deaktivieren der Objekte erklärt.