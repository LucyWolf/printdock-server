# PrintDock Server

**Status: concept – no code yet.** / **Stand: Konzept – noch kein Code.**

Central management for many printers and scanners on Linux – for offices, schools and public authorities.
Companion to the [PrintDock](https://github.com/LucyWolf/printdock) desktop app.

[English](#english) · [Deutsch](#deutsch)

---

## English

### Idea

When an organisation with hundreds of printers moves to Linux, nobody has an overview: where is toner running low,
which device is jammed, who uses which printer. PrintDock Server keeps all printers in one place; the PrintDock desktop
app logs in and gets "its" office printer automatically – printing and scanning feel like a local device, even
though everything goes through the server.

Same principle as PrintDock: **open standards only** (IPP/CUPS, eSCL/WSD, SNMP printer MIB), no manufacturer software.

### Roles

- **Admin** (web interface): add printers, assign them to rooms/departments/users, see all ink and toner levels
  at a glance, trigger maintenance remotely (cleaning, reports), alerts (e.g. e-mail when toner is below 10 %).
- **Report printers**: for models without a PrintDock template, the admin can report them from the web interface
  (model, product number – no serial numbers, no addresses), like in the desktop app.
- **User**: sees only their own printers with status and levels; logs in from the desktop app.

### Desktop app

- "Connect to server": address, user name, password.
- Assigned printers are set up automatically – nothing to search for or install.
- Faults and levels are visible to user and admin at the same time.

### Scanning

1. **Scan from the PC** (as in PrintDock today): the app asks the server, the server fetches the scan from the device
   and sends it back – preview, reordering, two-sided by hand, saving work as with a local scanner.
   Works even when PCs may not reach the printer network directly.
2. **Scan at the device** – the document arrives on the user's PC:
   - **"Next scan to me"**: in the app click "Collect scan at device"; the next scan at that device within
     two minutes goes to you. One shared target on the device, nothing to maintain per person.
   - **Target per user**: "scan to network folder / e-mail" with one entry per person in the device's address book;
     the server forwards each scan to that person's app.
   - *Later, if needed:* "Scan to computer" from the device panel via WSD, like on Windows.

### Data protection

- Logs contain counts only – no document names, no content.
- Scans stay on the server only until the app has collected them, then they are deleted.
- Encrypted connections (HTTPS) between app and server.

### Roadmap

1. Server with overview: printers, status, levels, admin and user (read-only).
2. App login: assigned printers set up automatically; scanning from the PC via the server.
3. Scanning at the device ("next scan to me", then targets per user).
4. Alerts by e-mail, maintenance remotely.
5. Login via LDAP / Active Directory.

Open: print via the server (central, counters per department) or directly to the printer (server only monitors).

---

## Deutsch

### Idee

Stellt ein Amt oder eine Firma mit Hunderten Druckern auf Linux um, fehlt der Überblick: Wo geht der Toner aus,
welches Gerät hat einen Stau, wer nutzt welchen Drucker. PrintDock Server hält alle Drucker an einer Stelle; die
Desktop-App PrintDock meldet sich an und bekommt „ihren“ Bürodrucker automatisch – Drucken und Scannen fühlen sich an
wie bei einem lokalen Gerät, obwohl alles über den Server läuft.

Gleicher Grundsatz wie bei PrintDock: **nur offene Standards** (IPP/CUPS, eSCL/WSD, SNMP-Drucker-MIB), keine
Herstellersoftware.

### Rollen

- **Admin** (Weboberfläche): Drucker hinzufügen, Räumen/Abteilungen/Benutzern zuordnen, alle Füllstände auf einen
  Blick, Wartung aus der Ferne (Reinigung, Berichte), Warnungen (z. B. Mail bei Toner unter 10 %).
- **Drucker melden**: Für Modelle ohne PrintDock-Vorlage kann der Admin sie aus der Weboberfläche melden
  (Modell, Produktnummer – keine Seriennummern, keine Adressen), wie in der Desktop-App.
- **Benutzer**: sieht nur die eigenen Drucker mit Status und Füllstand; meldet sich aus der Desktop-App an.

### Desktop-App

- „Mit Server verbinden“: Adresse, Benutzername, Passwort.
- Die zugewiesenen Drucker werden automatisch eingerichtet – nichts suchen, nichts installieren.
- Störungen und Füllstände sehen Benutzer und Admin gleichzeitig.

### Scannen

1. **Vom PC aus** (wie heute in PrintDock): Die App fragt den Server, der holt den Scan vom Gerät und schickt ihn
   zurück – Vorschau, Umsortieren, beidseitig von Hand, Speichern wie bei einem lokalen Scanner.
   Geht auch, wenn die PCs das Druckernetz nicht direkt erreichen dürfen.
2. **Am Gerät** – das Dokument landet auf dem PC:
   - **„Nächsten Scan zu mir“**: In der App „Scan am Gerät abholen“ klicken; der nächste Scan an diesem Gerät
     innerhalb von zwei Minuten geht an dich. Ein gemeinsames Ziel am Gerät, keine Pflege je Person.
   - **Ziel je Benutzer**: „Scan in Netzwerkordner / per Mail“ mit einem Eintrag je Person im Adressbuch des Geräts;
     der Server reicht jeden Scan an die App dieser Person weiter.
   - *Später bei Bedarf:* „An Computer scannen“ am Bedienfeld über WSD, wie unter Windows.

### Datenschutz

- Protokolle enthalten nur Zahlen – keine Dokumentnamen, keine Inhalte.
- Scans liegen nur so lange auf dem Server, bis die App sie abgeholt hat, dann werden sie gelöscht.
- Verschlüsselte Verbindung (HTTPS) zwischen App und Server.

### Fahrplan

1. Server mit Übersicht: Drucker, Status, Füllstände, Admin und Benutzer (nur lesen).
2. Anmeldung in der App: zugewiesene Drucker automatisch eingerichtet; Scannen vom PC über den Server.
3. Scannen am Gerät („Nächsten Scan zu mir“, danach Ziele je Benutzer).
4. Warnungen per Mail, Wartung aus der Ferne.
5. Anmeldung über LDAP / Active Directory.

Offen: Drucken über den Server (zentral, Zähler je Abteilung) oder direkt zum Drucker (Server überwacht nur).

---

License: MIT
