# Szenzorhálózat Szimuláció
## Az adatbázis-szerver
A `roberd.me:3306` címen futó docker konténer:
```yml
services:
  mysql:
    image: mysql:latest
    container_name: mysql
    restart: unless-stopped
    environment:
      MYSQL_ROOT_PASSWORD: <root_secret_here>
    ports:
      - "3306:3306"
    volumes:
      - roberdb_data:/var/lib/mysql
    network_mode: bridge

volumes:
  roberdb_data:
```
A connection string környezeti változóként van megadva a programnak:
```csharp
CONNECTION_STRING="server=roberd.me;port=3306;database=szenzorhalozat;user=szenzor;password=<szenzor_secret_here>"
```
## Az adatszerkezet
Az `szenzorhalozat` adatbázis táblái az EntityFramework code first stratégiájával vannak kezelve, a használt NuGet package-ek (a projekt .NET 10-et használ):
- Microsoft.EntityFrameworkCore (10.0.15)
- MySql.EntityFrameworkCore (10.0.12)

Az adatbázis a `Sensor` és a `Measurement` táblákból állnak, mindkettőhöz tartozik egy-egy C# class:

### Sensor
- Id (int): a szenzor egyedi azonosítója
- Type (string): a szenzor típusa (hogy mit tud mérni)
- Data (int): az adat, amit éppen érzékel a szenzor
- továbbá a MeasurementRanges statikus szótár tartalmazza az elérhető szenzor típusokat és azoknak mérési tartományait

### Measurement
- Id (int): a mérés egyedi azonosítója
- SensorId (Sensor): a mérést végző szenzor
- SensorKey (int): a mérést végző szenzor Id-je (JSON szerializáció végett)
- Time (DateTime): a mérés timestamp-je
- Reading (int): a szenzorról leolvasott adat