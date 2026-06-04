# 🛡️ Willkommen beim Projekt HexaBrawl

Dies ist die zentrale Dokumentation für unser Software Engineering 2 Projekt. Hier findest du alle Informationen zum way of work, dem Tech-Stack und unserem Fortschritt.

### 🚀 Schnellzugriff
*   **[Milestones übersicht](https://github.com/HexaBrawl/server/milestones)**  
    *(Hier findest du unsere Milestones und Ziele für die Sprints)*
*   **[Zum Scrum Board](https://github.com/orgs/HexaBrawl/projects/1)**  
    *(Unser aktiver Arbeitsstatus und Ticket-Verwaltung)*


### 📦 Repositories
Unser Projekt ist in ein **Frontend** (Android App) und ein **Backend** (Spring Boot Server) unterteilt:
*   **Backend:** [HexaBrawl/server](https://github.com/HexaBrawl/server)
*   **Frontend:** [HexaBrawl/app](https://github.com/HexaBrawl/app) 

### 💻 Way of work und Scrum-Rollen
Wir arbeiten mit feature branches und pull-request (https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow)
* Der main branch ist protected 
* Kein rebase und force push


#### Scrum Rollen: (Nicht final)
* Scrum-Master: Stefan Legat
* Product-Owner: Stefan Legat
* DEV-Ops: Stefan Legat
* Backend und Testing: Sonja Beißwänger, Sulz Josef, Aldin Cekic
* Frontend: Anja Aleksovska, Hobel Nicolas, Manuel Kotzent

## 🛠️ Tech Stack

### Frontend (Client)
* **Sprache:** Kotlin
* **Framework:** Android SDK mit Jetpack Compose
* **Networking:** WebSocket (STOMP)
* **Architektur:** MVVM (Model-View-ViewModel)

#### UI Skizzen
| Startoberfläche | Hauptmenü | Kampf | Kampagne |
| :---: | :---: | :---: | :---: |
| <img width="175" height="500" alt="Screenshot 2026-05-20 140138" src="https://github.com/user-attachments/assets/e9694ddd-1b8a-478d-9a45-1e63a9c7f9e4" /> | <img width="175" height="500" alt="Screenshot 2026-05-20 140207" src="https://github.com/user-attachments/assets/56245a9e-cbda-407c-b657-242aa7c7df40" /> | <img width="175" height="500" alt="Screenshot 2026-05-20 140245" src="https://github.com/user-attachments/assets/8c8f1835-7c5b-4ab1-8207-90bf4408df9f" /> | <img width="175" height="500" alt="Screenshot 2026-05-20 140325" src="https://github.com/user-attachments/assets/bec31e92-222f-40be-bd88-eaf728d8497e" /> 
| <div align="left">Einstellungen:<br>- Musik<br>- Sprache: Deutsch, Englisch<br>Start-Button<br>Spiel schließen</div> | <div align="left">Informationen<br>Auswahl Mehrspielermodus</div> | <div align="left">Auswahl Spielbeitritt</div> | <div align="left">Farbe auswählen<br>Name ändern<br>Bereit drücken |
<br>

### Backend (Server)
* **Sprache:** Kotlin
* **Framework:** Spring Boot 3.x
* **Echtzeit:** Spring WebSocket (STOMP Broker)
* **Datenbank:** PostgreSQL (Spring Data JPA)
<br>

### 📡 Netzwerkprotokoll
* **[Netzwerkprotokoll](https://github.com/HexaBrawl/server/wiki/Netzwerkprotokoll)**  
  *(STOMP/WebSocket Kommunikation zwischen Client und Server)*

<br>

### DevOps & Quality
* **CI/CD:** GitHub Actions (Automated Build & Test)
* **Code Quality:** SonarCloud Integration (Quality Gates)
* **VCS:** Git (Feature-Branch Workflow)

<br>

### WebSocket Verbindung
* **Endpoint:** ws://<server>/websocket-example-broker
* **Protokoll:** STOMP über WebSocket
* **Lokal (Emulator):** ws://10.0.2.2:8080/websocket-example-broker
* **Produktion:** ws://se2-demo.aau.at:53216/websocket-example-broker

<br>

### Datenstrukturen
* **Player** `{
    "playerId": "string",
    "name": "string",
    "color": "string",
    "sessionId": "string"
}`
  - Repräsentiert einen verbundenen Spieler. color wird vom Server zugewiesen (z.B. "RED", "BLUE"). sessionId ist die WebSocket-Session — intern, kommt nicht zum Client.

  ---
* **GameUnit** `{
    "unitId": "string",
    "playerId": "string",
    "hexX": "int",
    "hexY": "int",
    "type": "string"
  }`
  - Eine Einheit auf dem Spielfeld. hexX/hexY sind Offset-Koordinaten des Hexagon-Grids. type z.B. "SOLDIER".

  ---
* **GameState** `{
    "players": ["Player"],
    "units": ["GameUnit"],
    "currentTurnPlayerId": "string",
    "turnNumber": "int",
    "phase": "string"
  }`
  - Der komplette Spielzustand. phase ist WAITING (noch nicht alle Spieler), RUNNING (Spiel läuft) oder FINISHED. Wird bei jeder Änderung an alle Clients gebroadcastet.

  ---
* **Move** `{
    "playerId": "string",
    "unitId": "string",
    "toX": "int",
    "toY": "int"
  }`
  - Eine Bewegungsanfrage vom Client. Server validiert ob der Zug erlaubt ist.

  ---
* **ErrorMessage** `{
    "errorCode": "string",
    "message": "string"
  }`
  - Fehlermeldung — wird nur an den Sender geschickt, nicht gebroadcastet. errorCode z.B. NOT_YOUR_TURN, INVALID_MOVE, GAME_FULL.

<br>

  ---
### STOMP Endpoints (Client → Server)
* **/app/join**
  - Client meldet sich an.
  - Payload: `{
    "name": "string"
  }`
  - Response: Server schickt JoinResponse direkt an den Sender + broadcast /topic/game

  ---
* **/app/init**
  - Client fordert den aktuellen GameState an (z.B. nach Reconnect).
  - Payload: leer ("")
  - Response: Server schickt aktuellen GameState an /topic/game

  ---
* **/app/move**
  - Client sendet einen Zug.
  - Payload: Move-Objekt
  - Response (gültig): Broadcast GameState an /topic/game
  - Response (ungültig): ErrorMessage an /queue/errors (nur an Sender)


  ---
#### Topics (Server → Client)

* **/topic/game**
  - Hauptkanal. Wird gebroadcastet bei:
    - Spieler joint/disconnected
    - Spielstart
    - Zug wurde ausgeführt
    - Spielende
  - Payload: GameState

  ---

  ---
* **/queue/errors**
  - Fehlermeldungen — nur an den Sender, nicht an alle.
  - Payload: ErrorMessage

<br>

  ---
### Spielablauf (Sequenz)
```mermaid
sequenceDiagram
     participant C1 as Client 1
      participant S as Server
      participant C2 as Client 2

      C1->>S: /app/join
      S-->>C1: /topic/game (WAITING)

      C2->>S: /app/join
      Note over S: 2 Spieler → automatischer Start
      S-->>C1: /topic/game (RUNNING)
      S-->>C2: /topic/game (RUNNING)

      C1->>S: /app/move (gültig)
      S-->>C1: /topic/game (neuer State)
      S-->>C2: /topic/game (neuer State)

      C1->>S: /app/move (ungültig)
      S-->>C1: /queue/errors

      Note over C1,C2: Spielende
      S-->>C1: /topic/game (FINISHED)
      S-->>C2: /topic/game (FINISHED)
```