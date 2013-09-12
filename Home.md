Um das SDK mit der ImmobilienScout24-API zu nutzen, benötigt man die Berechtigung von ImmobilienScout24 in Form eines Key (Benutzer) und Secret (Passwort). Diese Berechtigung kann man kostenlos auf der Website des [ImmobilienScout24 Development Center](http://developer.immobilienscout24.de/rest-api/rest-api-zugang/) beantragen.

ImmobilienScout24 gibt Keys mit unterschiedlichen Berechtigungen aus. Bitte prüfen Sie deshalb vorerst, ob Sie berechtigt sind die jeweiligen Aktionen auszuführen.

- Abfragen von Listen mit allen Objekten ist jedem erlaubt.
- Abfragen von Listen mit eigenen Objekten (Maklerobjekte) ist nur erlaubt, wenn ein Account bei IS24 besteht. (Außer Basis-Account!).
- Export von Objekten sowie die Abfrage aller eigenen Objekte auf einmal, benötigt eine Berechtigung die extra bei IS24 anzufragen ist.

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