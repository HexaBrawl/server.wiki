<br>

# HexaBrawl – Netzwerkprotokoll

**Version:** 1.1
**Stand:** Mai 2026
**Transport:** STOMP über WebSocket (RFC 6455 / STOMP 1.2) sowie Raw-WebSocket
**Backend:** Spring Boot WebSocket + STOMP Broker
**Encoding:** UTF-8, Payloads als JSON

---

## 1. Überblick

HexaBrawl ist ein rundenbasiertes Strategiespiel auf einem Gitter. Die Kommunikation zwischen Client und Server erfolgt primär über STOMP-Frames über eine persistente WebSocket-Verbindung. Der Server verwaltet den autoritativen Spielzustand; Clients senden Aktionen und empfangen State-Updates.

### 1.1 Designprinzipien

- **Server-autoritativ:** Der Server ist Single Source of Truth. Clients senden Aktionen, der Server validiert und broadcastet das Ergebnis als vollständigen `GameState`.
- **Topic-basiertes Broadcasting:** Alle Spieler eines Matches abonnieren `/topic/game` und erhalten identische State-Updates.
- **Fehler-Feedback:** Validierungsfehler werden **nicht** gebroadcastet, sondern nur dem betroffenen Client privat über `/user/queue/errors` zestellt.

### 1.2 Endpoints

| Endpoint                               | Typ               | Zweck                                                    |
|----------------------------------------|-------------------|----------------------------------------------------------|
| `ws://<host>/websocket-example-broker` | STOMP-WebSocket   | Haupt-Spielkommunikation (STOMP Broker)                  |
| `ws://<host>/websocket-example-handler`| Raw WebSocket     | Einfacher Echo-Handler (Demo/Test, kein Spielprotokoll)  |
| `GET /health`                          | HTTP REST         | Serverstatus und Spielinformationen                      |
| `POST /test/**`                        | HTTP REST         | Test-Endpunkte (für automatisierte Tests)                |

---

## 2. Verbindungsaufbau

### 2.1 Handshake (STOMP)

Der Client öffnet eine WebSocket-Verbindung gegen `/websocket-example-broker` und sendet einen STOMP `CONNECT`-Frame. z
```
CONNECT
accept-version:1.2

```

**Server-Antwort:**

```
CONNECTED
version:1.2

```

Nach dem Verbindungsaufbau sollte der Client `/topic/game` und `/user/queue/errors` abonnieren.

### 2.2 Raw-WebSocket-Handler

Der Endpunkt `/websocket-example-handler` echot jede eingehende Nachricht zurück:

```
Client → Server:  "Hallo"
Server → Client:  "echo from handler: Hallo"
```

Dieser Endpunkt ist nicht Teil des Spielprotokolls.

### 2.3 Sequenzdiagramm: Verbindungsaufbau & Spielstart

```mermaid
sequenceDiagram
    autonumber
    actor A as Spieler A
    actor B as Spieler B
    participant S as STOMP Broker

    rect rgb(240, 248, 255)
        Note over A,S: Phase 1 — Spieler A verbindet & joint
        A->>S: WS Handshake (HTTP Upgrade)
        S-->>A: 101 Switching Protocols
        A->>S: CONNECT
        S-->>A: CONNECTED
        A->>S: SUBSCRIBE /topic/game
        A->>S: SUBSCRIBE /user/queue/errors
        A->>S: SEND /app/join "SpielerA"
        S-->>A: /topic/game — WAITING_FOR_PLAYERS
    end

    rect rgb(245, 255, 240)
        Note over B,S: Phase 2 — Spieler B verbindet & Spiel startet
        B->>S: CONNECT + SUBSCRIBE
        B->>S: SEND /app/join "SpielerB"
        par Broadcast an alle Subscriber
            S-->>A: /topic/game — IN_PROGRESS
        and
            S-->>B: /topic/game — IN_PROGRESS
        end
    end
```

---

## 3. Spielbeitritt (Join)

### 3.1 Destinations

| Richtung        | Destination           | Zweck                                      |
|-----------------|-----------------------|--------------------------------------------|
| Client → Server | `/app/join`           | Spiel beitreten (Spielername als String)   |
| Client → Server | `/app/init`           | Aktuellen State abrufen                    |
| Server → Client | `/topic/game`         | Broadcast des aktuellen `GameState`        |
| Server → Client | `/user/queue/errors`  | Privates Fehler-Feedback (nur an Sender)   |

### 3.2 Join-Logik

- Maximal **2 Spieler** können beitreten (`MAX_PLAYERS = 2`) (bis jetzt).
- Spieler 1 erhält die Farbe `RED`, Spieler 2 `BLUE`.
- Ein Spieler mit demselben Namen wird nicht doppelt hinzugefügt.
- Ist das Spiel bereits voll, wird ein `ErrorMessage` (`GAME_FULL`) an den anfragenden Client gesendet – **kein** Broadcast auf `/topic/game`.
- Sobald 2 Spieler beigetreten sind, startet das Spiel **automatisch**:
  - Jeder Spieler startet mit einer Basis (Haus) und einer Startpositionen.
  - `SKELETON / GRABSTEIN` wird bei der Initialisierung explizit ausgeschlossen.
  - `currentTurn` wird auf Spieler 1 gesetzt, `status` wechselt auf `IN_PROGRESS`.

**Request (`/app/join`):** Payload ist ein einfacher String (Spielername).

```
SEND
destination:/app/join

"SpielerA"^@
```

**Broadcast auf `/topic/game` (nach Beitritt des 1. Spielers):**

```json
{
  "players": [
    { "name": "SpielerA", "sessionId": "abc123", "color": "RED" }
  ],
  "units": [],
  "currentTurn": null,
  "status": "WAITING_FOR_PLAYERS"
}
```

**Broadcast auf `/topic/game` (nach Beitritt des 2. Spielers – Spiel startet):**

```json
{
  "players": [
    { "name": "SpielerA", "sessionId": "abc123", "color": "RED" },
    { "name": "SpielerB", "sessionId": "def456", "color": "BLUE" }
  ],
  "currentTurn": "SpielerA",
  "status": "IN_PROGRESS"
}
```

**Fehler (privat auf `/user/queue/errors`) wenn Spiel voll:**

```json
{
  "errorCode": "GAME_FULL",
  "message": "Beitritt verweigert: Spiel ist voll."
}
```

---

## 4. Gameplay

### 4.1 Einheiten und Startaufstellung

Jeder Spieler erhält am Anfang ein Haus. Das Haus stellt die Basis da. `SKELETON/Grabstein` ist kein spielbarer Einheitentyp, sondern ein Spielzustand (siehe §4.4).

> **Koordinatensystem:** Einfache kartesische `(x, y)`-Integer-Koordinaten.

### 4.2 Destinations

| Richtung        | Destination          | Zweck                                        |
|-----------------|----------------------|----------------------------------------------|
| Client → Server | `/app/move`          | Einheit bewegen (löst ggf. Kampf aus)        |
| Server → Client | `/topic/game`        | Broadcast des aktualisierten `GameState`     |
| Server → Client | `/user/queue/errors` | Privates Fehler-Feedback (nur an Sender)     |

### 4.3 Payload: Move

**Request (`/app/move`):**

```json
{
  "player": "SpielerA",
  "type": "INFANTRY",
  "fromX": 3,
  "fromY": 2,
  "toX": 3,
  "toY": 3
}
```

| Feld     | Typ      | Beschreibung                                    |
|----------|----------|-------------------------------------------------|
| `player` | String   | Name des Spielers, der die Aktion ausführt      |
| `type`   | UnitType | Einheitentyp: `ARCHER`, `INFANTRY`, `CAVALRY`, `SKELETON`  |
| `fromX`  | Int      | Aktuelle x-Koordinate der Einheit               |
| `fromY`  | Int      | Aktuelle y-Koordinate der Einheit               |
| `toX`    | Int      | Ziel-x-Koordinate                               |
| `toY`    | Int      | Ziel-y-Koordinate                               |

**Validierungsregeln (serverseitig, mit Fehler-Feedback):**

| Bedingung                                  | Fehlercode        |
|--------------------------------------------|-------------------|
| Spiel nicht im Status `IN_PROGRESS`        | `GAME_NOT_STARTED`|
| `move.player != currentTurn`               | `NOT_YOUR_TURN`   |
| Einheit nicht gefunden / falsche Position  | `INVALID_MOVE`    |
| Zielfeld von eigener Einheit belegt        | `INVALID_MOVE`    |

Bei Fehler: kein Broadcast auf `/topic/game`, stattdessen `ErrorMessage` auf `/user/queue/errors`.

**Nach erfolgreichem Zug:** `currentTurn` wechselt automatisch zum anderen Spieler. Es gibt keine separate `endTurn`-Aktion.

### 4.4 Kampfsystem (Combat)

Bewegt ein Spieler eine Einheit auf ein Feld, das von einer **feindlichen (nicht-SKELETON)** Einheit belegt ist, wird **automatisch Kampf ausgelöst**. Es gibt keine separate Angriffs-Action.

#### Kampf-Auflösung (Rock-Paper-Scissors)

| Angreifer  | besiegt   |
|------------|-----------|
| INFANTRY   | CAVALRY   |
| CAVALRY    | ARCHER    |
| ARCHER     | INFANTRY  |

- **Angreifer gewinnt:** Defender wird **aus dem Spiel entfernt**, Angreifer rückt auf das Feld vor.
- **Defender gewinnt:** Angreifer wird **aus dem Spiel entfernt**, Defender bleibt auf seinem Feld.
- **Unentschieden** (z. B. gleicher Typ): Beide werden **aus dem Spiel entfernt**, niemand rückt vor.

#### SKELETON-Hinweis

`SKELETON` ist ein reservierter Typ im `UnitType`-Enum. Im aktuellen Backend wird bei Kampfauflösung **keine** SKELETON-Einheit erzeugt – besiegte Einheiten werden direkt aus dem `units`-Array entfernt (`gameState.units.remove(...)`). Der Typ und die zugehörigen Filterregeln im Code (`it.type != UnitType.SKELETON`) sind für eine mögliche zukünftige Erweiterung vorgesehen.

#### Beispiel: INFANTRY greift CAVALRY an

```mermaid
sequenceDiagram
    autonumber
    actor A as Spieler A (am Zug)
    actor B as Spieler B
    participant S as Server

    A->>S: /app/move INFANTRY (3,2)→(6,5)
    rect rgb(255, 248, 240)
        Note over S: Zielfeld belegt von CAVALRY (SpielerB)
        Note over S: INFANTRY beats CAVALRY → Angreifer gewinnt
        Note over S: CAVALRY entfernt, INFANTRY rückt auf (6,5)
    end
    par Broadcast an beide Spieler
        S-->>A: /topic/game (currentTurn: SpielerB)
    and
        S-->>B: /topic/game (currentTurn: SpielerB)
    end
```

#### Beispiel: Unentschieden

```mermaid
sequenceDiagram
    autonumber
    actor A as Spieler A (am Zug)
    actor B as Spieler B
    participant S as Server

    A->>S: /app/move ARCHER → (5,5)
    rect rgb(255, 240, 240)
        Note over S: ARCHER vs ARCHER → Draw
        Note over S: Beide entfernt
    end
    par Broadcast an beide Spieler
        S-->>A: /topic/game (2 Einheiten entfernt)
    and
        S-->>B: /topic/game (2 Einheiten entfernt)
    end
```

### 4.5 Sequenzdiagramm: Normaler Spielzug (kein Kampf)

```mermaid
sequenceDiagram
    autonumber
    actor A as Spieler A (am Zug)
    actor B as Spieler B
    participant S as Server

    A->>S: /app/move INFANTRY (3,2)→(3,3)
    S->>S: Validierung (Status, Turn, Zielfeld frei)

    alt Zug gültig
        rect rgb(240, 255, 240)
            Note over S: GameState aktualisiert, currentTurn → SpielerB
            par Broadcast an beide Spieler
                S-->>A: /topic/game (currentTurn: SpielerB)
            and
                S-->>B: /topic/game (currentTurn: SpielerB)
            end
        end
    else Validierungsfehler
        rect rgb(255, 240, 240)
            S-->>A: /user/queue/errors (ErrorMessage)
            Note over B: kein Broadcast an B
        end
    end
```

### 4.6 Spielende (Disconnect)

Es gibt keine explizite Siegbedingung nach Zügen in der aktuellen Version. Das Spiel endet, wenn ein Spieler die Verbindung trennt:

- Der `DisconnectHandler` prüft, ob die Session zu einem Spieler gehört.
- Nur wenn der Spieler bekannt ist: Spieler und seine Einheiten werden entfernt.
  - War das Spiel `IN_PROGRESS`: `status` → `FINISHED`, `currentTurn` → `null`.
  - War das Spiel `WAITING_FOR_PLAYERS`: Status bleibt unverändert (`WAITING_FOR_PLAYERS`), kein Status-Wechsel.
- Broadcast an `/topic/game`.

```json
{
  "players": [
    { "name": "SpielerA", "sessionId": "abc123", "color": "RED" }
  ],
  "units": [
    { "player": "SpielerA", "x": 2, "y": 2, "type": "ARCHER" }
  ],
  "currentTurn": null,
  "status": "FINISHED"
}
```

---

## 5. Error Handling

### 5.1 Error-Channel

Fehler werden **privat** über `/user/queue/errors` an den betroffenen Client gesendet. Der Channel wird vom Spring STOMP-Broker über `convertAndSendToUser` mit der WebSocket-SessionID adressiert. Kein Broadcast auf `/topic/game`.

### 5.2 ErrorMessage-Format

```json
{
  "errorCode": "NOT_YOUR_TURN",
  "message": "Es ist nicht dein Zug!"
}
```

### 5.3 Fehlercodes

| `errorCode`        | Auslöser                                              | Endpunkt       |
|--------------------|-------------------------------------------------------|----------------|
| `NOT_YOUR_TURN`    | `move.player != currentTurn`                          | `/app/move`    |
| `INVALID_MOVE`     | Einheit nicht gefunden, Ziel blockiert oder besetzt  | `/app/move`    |
| `GAME_FULL`        | 3. Spieler versucht beizutreten                       | `/app/join`    |
| `GAME_NOT_STARTED` | Move-Action bei Status ≠ `IN_PROGRESS`                | `/app/move`    |

---

## 6. Datenmodell

### 6.1 GameState

```json
{
  "players":     [ Player ],
  "units":       [ GameUnit ],
  "currentTurn": "String | null",
  "status":      "WAITING_FOR_PLAYERS | IN_PROGRESS | FINISHED"
}
```

### 6.2 Player

```json
{
  "name":      "String",
  "sessionId": "String",
  "color":     "RED | BLUE"
}
```

### 6.3 GameUnit

```json
{
  "player": "String",
  "x":      "Int",
  "y":      "Int",
  "type":   "ARCHER | INFANTRY | CAVALRY | SKELETON"
}
```

> `SKELETON` ist im `UnitType`-Enum vorhanden, wird aber im aktuellen Backend **nicht** aktiv auf das Board gesetzt. Besiegte Einheiten werden direkt aus der `units`-Liste entfernt.

### 6.4 Move

```json
{
  "player": "String",
  "type":   "ARCHER | INFANTRY | CAVALRY",
  "fromX":  "Int",
  "fromY":  "Int",
  "toX":    "Int",
  "toY":    "Int"
}
```

### 6.5 ErrorMessage

```json
{
  "errorCode": "NOT_YOUR_TURN | INVALID_MOVE | GAME_FULL | GAME_NOT_STARTED",
  "message":   "String"
}
```

### 6.6 StompMessage (generisch)

Für einfache Text-Nachrichten via `/app/object` (Test/Demo). Der Server echot die Nachricht unverändert auf `/topic/rcv-object`.

```json
{
  "from": "String",
  "text": "String"
}
```

---

## 7. REST-Endpunkte

### 7.1 Health-Check

```
GET /health
```

**Response:**

```json
{
  "status":           "UP",
  "service":          "HexaBrawl Game Server",
  "version":          "1.0.0",
  "timestamp":        "2026-05-18 14:32:11",
  "gameStatus":       "WAITING_FOR_PLAYERS",
  "connectedPlayers": 1,
  "maxPlayers":       2
}
```

### 7.2 Test-Endpunkte (`/test/**`)

Diese Endpunkte dienen der Testautomatisierung. Sie triggern dieselbe Spiellogik wie die STOMP-Endpunkte und broadcasten den `GameState` auf `/topic/game`. **Fehler-Feedback wird hier nicht gesendet** (kein Error-Channel).

| Method | Path          | Body           | Beschreibung                                    |
|--------|---------------|----------------|-------------------------------------------------|
| POST   | `/test/join`  | `"SpielerA"`   | Spieler beitreten (mit generierter sessionId)   |
| POST   | `/test/move`  | Move (JSON)    | Einheit bewegen (inkl. Combat-Logik)            |
| POST   | `/test/init`  | –              | Vollständiger Reset (Spieler + Einheiten)       |
| POST   | `/test/reset` | –              | Spieler behalten, Einheiten auf Startpositionen |

---

## 8. Sicherheitsbetrachtungen

> **Hinweis:** Folgende Sicherheitsmaßnahmen sind in der aktuellen Implementierung **nicht** umgesetzt:

- **CORS:** `setAllowedOrigins("*")` – alle Ursprünge erlaubt.


---

## 9. Anhang

### 9.1 Beispiel: Voller Match-Ablauf mit Kampf

```mermaid
sequenceDiagram
    autonumber
    actor A as Spieler A
    actor B as Spieler B
    participant S as Server

    rect rgb(240, 248, 255)
        Note over A,S: Setup-Phase
        A->>S: CONNECT + SUBSCRIBE
        B->>S: CONNECT + SUBSCRIBE
        A->>S: /app/join "SpielerA"
        S-->>A: /topic/game (WAITING_FOR_PLAYERS)
        B->>S: /app/join "SpielerB"
        par Spielstart-Broadcast
            S-->>A: /topic/game (IN_PROGRESS)
        and
            S-->>B: /topic/game (IN_PROGRESS)
        end
    end

    rect rgb(245, 255, 240)
        Note over A,S: Gameplay-Phase
        loop Spielzüge
            A->>S: /app/move (freies Feld)
            par
                S-->>A: /topic/game (currentTurn: SpielerB)
            and
                S-->>B: /topic/game (currentTurn: SpielerB)
            end

            B->>S: /app/move (feindliche Einheit → Kampf)
            Note over S: Combat resolved → besiegte Einheit entfernt
            par
                S-->>A: /topic/game (SKELETON auf Board)
            and
                S-->>B: /topic/game (SKELETON auf Board)
            end
        end
    end

    rect rgb(255, 240, 240)
        Note over B,S: Spieler B trennt Verbindung
        S-->>A: /topic/game (status: FINISHED)
    end
```

### 9.2 Referenzen

- STOMP 1.2 Specification – https://stomp.github.io/stomp-specification-1.2.html
- Spring WebSocket / STOMP – https://docs.spring.io/spring-framework/reference/web/websocket/stomp.html
- RFC 6455 (WebSocket Protocol) – https://datatracker.ietf.org/doc/html/rfc6455

### 9.3 Relevante Klassen (Server)

| Klasse                  | Paket            | Zweck                                                   |
|-------------------------|------------------|---------------------------------------------------------|
| `WebSocketBrokerConfig` | `config`         | STOMP-Broker-Konfiguration, Endpoints                   |
| `WebSocketHandlerConfig`| `config`         | Raw-WebSocket-Handler-Konfiguration                     |
| `WebSocketBrokerController` | `controller` | STOMP Message Mappings (`/app/**`), Fehler-Routing      |
| `HealthController`      | `controller`     | REST `GET /health`                                      |
| `GameService`           | `model`          | Spiellogik, State-Management, Join/Move/Disconnect      |
| `CombatService`         | `model`          | Kampf-Auflösung (Rock-Paper-Scissors), SKELETON-Logik   |
| `CombatResult`          | `model`          | Ergebnis-DTO eines Kampfes                              |
| `DisconnectHandler`     | `model`          | Session-Disconnect-Behandlung, Broadcast                |
| `ErrorCode`             | `model`          | Enum: `NOT_YOUR_TURN`, `INVALID_MOVE`, `GAME_FULL`, `GAME_NOT_STARTED` |
| `ErrorMessage`          | `model`          | Fehler-DTO (errorCode + message)                        |
| `GameState`             | `model`          | Spielzustand (Datenmodell)                              |
| `GameUnit`              | `model`          | Einheit inkl. `SKELETON`-Typ (Datenmodell)              |
| `Player`                | `model`          | Spieler (Datenmodell)                                   |
| `Move`                  | `model`          | Zugaktion (Datenmodell)                                 |
| `WebSocketHandlerImpl`  | `websocket`      | Raw-WebSocket Echo-Handler                              |
| `TestController`        | `websocket.test` | REST Test-Endpunkte (`/test/**`)                        |

---
