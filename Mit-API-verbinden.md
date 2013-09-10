Um die Funktionen nutzen zu können die über das Immocaster SDK zur Verfügung stehen, muss man sich über das SDK mit der ImmobilienScout24 API verbinden. Hierfür benötigen Sie als Zugangsdaten den oAuth-Key und oAuth-Secret, welche kostenlos auf der [Developer-Website von ImmobilienScout24](http://developer.immobilienscout24.de/rest-api/rest-api-zugang/) angefordert werden können.  Für die Verbindung zur ImmobilienScout24 API über das SDK ist ein einfaches Script nötig, welches die Verbindung startet. Das SDK muss zuerst geladen und dann lediglich KEY und SECRET als Parameter in die Instanz ($oImmocaster) übergeben werden. Als erster Parameter wird der Namespace für das Objekt übergeben.
```php
    <?php
    
    // SDK laden
    require_once('Immocaster/Sdk.php');

    // Verbinden
    $sImmobilienScout24Key = 'KEY';
    $sImmobilienScout24Secret = 'SECRET';
    $oImmocaster = Immocaster_Sdk::getInstance(
    'is24',
    $sImmobilienScout24Key,
    $sImmobilienScout24Secret
    );
    ?>
```