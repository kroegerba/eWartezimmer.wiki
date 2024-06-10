

# Code  
## Ausführung  
#### Konfiguration  
Der Code erwartet als Konfiguration eine Umgebungsvariable namens "eWartezimmerAdminKey", deren Inhalt als Admin-Passwort behandelt wird.  
(Hierdurch entsteht der Endpoint: <BaseUrl>/Home/Admin/{AdminKey} welcher zum Nutzen des Codes in der Rolle Administrator benötigt wird.)  
#### Dev-Umgebung
In der Dev-Umgebung kann der Code mittels ```dotnet run``` ausgeführt werden.  
Falls er noch nicht kompiliert ist passiert dies automatisch.  
Mit ```dotnet clean``` kann das lokale Debug-Release "aufgeräumt" werden. (Manchmal löst dies schon etwaige Probleme.)  
  
#### Prod-Umgebung  
In der Prod-Umgebung wurde mittels ```dotnet publish -c Release``` ein Release gebaut.  
Dieses wurde als Site im dortigen IIS konfiguriert.  
  
## Abhängigkeiten  
Zum Anzeigen der Karte in der Patienten-Ansicht nutzen wir [OpenStreetMap](https://www.openstreetmap.org/).  
Zum Anzeigen des Kreises in der Patienten-Ansicht nutzen wir [Leaflet.js](https://leafletjs.com/).  
  
## Programmablauf und Struktur  
Haupteinstiegspunkt ist die Datei Program.cs welches implizit die Main-Methode ist, da es sich um kein sogenanntes "Program.Main" style program handelt. Hierin enthalten ist die Konfiguration der ASP.NET Middleware. Es werden die Services:  
  
- ControllersWithViews (ASP.NET MVC)  
- SignalR (open-source, Echtzeit-Messaging Framework von Microsoft)  
- Singleton<QueueManager> (eigene Klasse zur Objektverwaltung)  
  
geladen und eine BaseUrl ermittelt.

# Historie  
Der Verlauf der Entwicklung orientierte sich zuerst am Patienten. Zuerst sollte eine Karte angezeigt, werden können. Hierzu wurde das Leaflet-Tutorial "Quick Start" genutzt, die Kapitel: "Setting up the Map", "Markers Circles Poligons" waren hierbei relevant: https://leafletjs.com/examples/quick-start/

Da die Entwickler mit SignalR für Echtzeit-Kommunikation bereits vertraut waren, nutzten sie die Dokumentation zu Hubs von SignalR als Schablone:
https://learn.microsoft.com/en-us/aspnet/core/signalr/hubs?view=aspnetcore-8.0

Vom Patienten ausgehend, wurde als nächstes eine Listenverwaltung und anschließend eine Adminverwaltung hinzuprogrammiert.