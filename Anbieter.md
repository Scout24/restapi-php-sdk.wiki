Hier finden Sie Methoden um Informationen rund um den Anbieter/Makler auszulesen.

Um das Logo eines Anbieters über die API von ImmobilienScout24 auszulesen, benötigt man lediglich den Nutzernamen des Accounts.

## Logo auslesen

```php
<?php

$aParameter = array('username'=>'USERNAME');
$res = $oImmocaster->getLogo($aParameter);

?>
```

#### Rückgabe

Als Rückgabewert erhält man den Pfad zum Logo des Anbieters. Natürlich muss im Codebeispiel "USERNAME" vorher noch mit dem Nutzernamen des Anbieters ersetzt werden.

#### Parameter

**username** - Der Benutzername des Anbieters, der bei ImmobilienScout24 verwendet wird. Wichtig ist hierbei, dass die Applikation über diesen Account erfolgreich zertifiziert wurde.