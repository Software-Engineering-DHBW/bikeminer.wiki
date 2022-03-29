# Container

## Zugangsdaten

### Datenbankzugriff
* User: ```profi```
* Passwort: ```bikeminerdb```

### Beispieluser
* User: ```testUser```
* Passwort: ```123```

## Datenbanktabellen

### Schema ```bikeminer```

### Tabellen

#### ```bikeminer.Users```

| **userID** | **userName** | **password** | **email** | **coins** |
| ----- | ----- | ----- | ----- | ----- |
| int | string | string | string | float |

#### ```bikeminer.History```

| **historyID** | **userID** | **receivedCoins** | **distanceTraveled** | **dateTime** |
| --- | --- | --- | --- | --- |
| int | int| float | float | datetime |

#### ```bikeminer.Coordinates```

| **coordID** | **tourID** | **tourNumber** | **userID** | **longitude** | **latidude** | **datetime** |
| --- | --- | --- | --- | --- | --- | --- |
| int | int| int | int | float | float | datetime |
