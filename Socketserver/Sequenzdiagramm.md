# Sequenzdiagramm: TLS-Chat in `Program.cs`

Das Diagramm bildet den Ablauf in `Program.cs` ab. Zuerst wird der Server
gestartet, danach verbindet sich ein Client. Der Standard-Port ist `5050`;
`SOCKETSERVER_PORT` kann ihn überschreiben.

```mermaid
sequenceDiagram
    autonumber
    actor User as Bedienperson
    participant Server as Serverprozess
    participant P12 as P12_Zertifikat
    participant Client as Clientprozess
    participant CRT as CRT_Zertifikat

    User->>Server: Startmodus "s" und Server-Benutzername
    Server->>Server: Port und P12-Pfad auflösen
    User->>Server: P12-Passwort eingeben (Eingabe verborgen)
    Server->>P12: Zertifikat samt privatem Schlüssel laden
    P12-->>Server: Serverzertifikat + privater Schlüssel
    Server->>Server: Prüfen: privater Schlüssel vorhanden
    Server->>Server: TcpListener auf allen Schnittstellen starten
    Server->>Server: AcceptTcpClient aufrufen und pro Client einen Handler-Thread starten

    User->>Client: Startmodus "c", Server-Host und Benutzername
    Client->>CRT: Öffentliches Zertifikat aus PEM-Datei laden
    CRT-->>Client: Zertifikat zum Anpinnen
    Client->>Server: TCP-Verbindung zum Host und Port
    Server->>Client: TLS-Serverzertifikat präsentieren
    Client->>Client: SHA-256-Fingerabdruck und Gültigkeitszeitraum prüfen
    alt Fingerabdruck stimmt und Zertifikat ist zeitlich gültig
        Client->>Server: TLS-Handshake fortsetzen (TLS 1.2 oder 1.3)
        Server-->>Client: TLS-Verbindung hergestellt
        Note over Client,Server: Nur der Server weist sich per Zertifikat aus. Der Client sendet kein Client-Zertifikat.
        Note over User,Client: Der Client-Benutzername wird nicht beim TLS-Login übertragen.

        loop Chat läuft
            User->>Client: Nachricht eingeben
            Client->>Server: TLS-geschützte Nachricht "[Benutzername]: Text"
            Server->>Server: Nachricht lesen und in der Konsole ausgeben
            Server-->>Client: Nachricht an alle anderen verbundenen Clients verteilen
            User->>Server: Optional: Servernachricht eingeben
            Server-->>Client: "[Servername]: Text" an verbundene Clients verteilen
        end
    else Fingerabdruck falsch oder Zertifikat abgelaufen/nicht gültig
        Client--xServer: TLS-Handshake abgelehnt
        Client-->>User: TLS-Prüfung fehlgeschlagen
    end
```

Falls die Vorschau Mermaid nicht unterstützt, zeigt diese Ablaufübersicht
denselben Ablauf direkt in Markdown:

| Reihenfolge | Sender → Empfänger | Ablauf |
|---|---|---|
| 1 | Bedienperson → Server | Modus `s`, Servername und Passwort für `certificate.p12` eingeben |
| 2 | Server → `certificate.p12` | Zertifikat und privaten Schlüssel laden; Schlüssel prüfen |
| 3 | Server → Netzwerk | Auf dem konfigurierten Port lauschen und Client-Verbindungen annehmen |
| 4 | Bedienperson → Client | Modus `c`, Server-Host und Benutzernamen eingeben |
| 5 | Client → `certificate.crt` | Öffentliches Zertifikat zum Anpinnen laden |
| 6 | Client → Server | TCP-Verbindung öffnen; TLS-Handshake starten |
| 7 | Server → Client | Serverzertifikat präsentieren |
| 8 | Client lokal | SHA-256-Fingerabdruck und Gültigkeitszeitraum prüfen |
| 9a | Client ↔ Server | Bei gültigem Zertifikat TLS 1.2/1.3 aufbauen; Chatnachrichten verschlüsselt austauschen |
| 9b | Client → Bedienperson | Bei ungültigem Zertifikat den TLS-Handshake ablehnen und Fehler melden |

## Einordnung von Zertifikat und Login

- Der Server lädt `certificate.p12`; sie muss den privaten Schlüssel enthalten.
  Das Passwort wird nur beim Start des Servers abgefragt.
- Der Client lädt `certificate.crt` und akzeptiert das Serverzertifikat nur,
  wenn dessen SHA-256-Fingerabdruck übereinstimmt und es zeitlich gültig ist.
- Es gibt keinen separaten Benutzername-/Passwort-Login und keine
  Client-Zertifikatsprüfung. Der vom Client eingegebene Benutzername wird
  lediglich als Präfix an Chatnachrichten angehängt.
