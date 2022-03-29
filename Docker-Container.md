# Container
Für die Datenbank als auch die API wurden Container erstellt.

## FastAPI Container
`servicename: fastapi`

### Offene Ports:
Hostport: `8000` 

Containerport: `8000` 

### Zugangsdaten für die Nutzung der API

#### Testbenutzer
* User: ```testUser```
* Passwort: ```123```


## MariaDB Container
`servicename: bikedb`
### Offene Ports:
Hostport: `8080` - für das Testen, ist in `final release` nicht offen, nur im Branch `unittest`

Containerport: `3306` - für Empfang der Queries

Sollte die Datenbank neu initiert werden muss der Ordner `bikeminer/containers/db` gelöscht werden. Dies dient dazu die Datenbank zurück zu setzen.

### Datenbankzugriff
* User: ```profi```
* Passwort: ```bikeminerdb```
* Datenbank: ```bikeminer```

Falls das Root-Passwort benötigt wird kann es in `bikeminer/containers/docker-compose.yml` eingesehen werden

### Datenbanktabellen

#### Schema/Datenbank ```bikeminer```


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
