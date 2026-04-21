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
| <img width="155" height="300" alt="image" src="https://github.com/user-attachments/assets/a0f706c0-133d-49f6-8772-ded375b0a18f" /> | <img width="155" height="300" alt="image" src="https://github.com/user-attachments/assets/c3f8dc22-3319-42b2-9f39-e500b8e0e92a" /> | <img width="155" height="300" alt="image" src="https://github.com/user-attachments/assets/bf55f725-df3b-42e5-ab14-865d01e99c4a" /> | <img width="155" height="300" alt="image" src="https://github.com/user-attachments/assets/355ed9f8-4609-4113-8481-582ef2752497" /> |
| <div align="left">Einstellungen:<br>- Musik<br>- Sprache: Deutsch, Englisch<br>Start-Button<br>Spiel schließen</div> | <div align="left">Informationen<br>Kämpfen<br>Kampagne</div> | <div align="left">Auswahl Bot – Spieler 1v1<br>Zufällige Map aus Kampagne</div> | <div align="left">ca. 30 Levels<br>Verschiedene Themes<br>z.B.:<br>- 1-10 Graslandschaft<br>- 11 - 20 Wasser<br>- 21 – 30 Lava |
<br>
<p align="center">
<img width="300" height="200" alt="image" src="https://github.com/user-attachments/assets/f30b85cf-5bc5-42ab-ac64-95ff6c95f9a7" />
</p>
<br>
<br>


**Regeln:**
<p align="center">
<img width="486" height="363" alt="image" src="https://github.com/user-attachments/assets/7f37bc6c-8f3a-4a9b-87f9-cfc739f1bb15" />
</p>
<p align="center">
<img width="396" height="218" alt="image" src="https://github.com/user-attachments/assets/86a60179-6af1-4dc3-b6c7-e3df3a383a68" />
</p>

Das Spiel wird auf Sechseckfeldern gespielt. Jedes Feld deiner Farbe generiert 1 Gold pro Runde.  Es gibt keine separaten Provinzen. Dein gesamtes Gold fließt in eine einzige Schatzkammer. Wird ein Gebietsteil von deinem Hauptzentrum abgeschnitten, wird er grau/inaktiv. Inaktive Gebiete bringen 0 Gold. Alle Truppen in abgeschnittenen Gebieten sterben sofort. Erst bei Wiederherstellung der Verbindung wird das Land wieder aktiv.

<p align="center">
<img width="446" height="333" alt="image" src="https://github.com/user-attachments/assets/08364866-3121-4148-86a1-183dc9449746" /> 
</p>
<p align="center">
<img width="443" height="328" alt="image" src="https://github.com/user-attachments/assets/905a157d-46c2-4519-8537-c202eea3c28b" />
</p>
<p align="center">
<img width="417" height="286" alt="image" src="https://github.com/user-attachments/assets/7a1567de-7c2b-42ec-91c7-02764cd50067" />
</p>
<p align="center">
<img width="468" height="275" alt="image" src="https://github.com/user-attachments/assets/f1cdf3a0-430a-4303-adca-bd62a43b3820" />
</p>
<p align="center">
<img width="480" height="285" alt="image" src="https://github.com/user-attachments/assets/7b8f2e42-f10e-47f4-ace2-3e885fed6d32" />
</p>

> Die Bilder wurden mit Copilot-AI anhand des Erklärungstextes generiert, um die Regeln des Spiels besser darzustellen.

* Link zum PDF: [Spielregeln](https://github.com/user-attachments/files/26545010/Spielregeln.pdf)
<br>

### Backend (Server)
* **Sprache:** Kotlin
* **Framework:** Spring Boot 3.x
* **Echtzeit:** Spring WebSocket (STOMP Broker)
* **Datenbank:** PostgreSQL (Spring Data JPA)

### DevOps & Quality
* **CI/CD:** GitHub Actions (Automated Build & Test)
* **Code Quality:** SonarCloud Integration (Quality Gates)
* **VCS:** Git (Feature-Branch Workflow)

### WebSocket Verbindung
* **Endpoint:** ws://<server>/websocket-example-broker
* **Protokoll:** STOMP über WebSocket
* **Lokal (Emulator):** ws://10.0.2.2:8080/websocket-example-broker
* **Produktion:** ws://se2-demo.aau.at:53216/websocket-example-broker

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

  ---
### STOMP Endpoints (Client → Server)
* **/app/join**
  - Client meldet sich an.
  `Payload:
  {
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
* **/app/start-game**
  - Host startet die Partie (mind. 2 Spieler müssen verbunden sein).
  - Payload: leer
  - Response: Broadcast an /topic/game mit phase: "RUNNING" + Startpositionen der Units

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
* **/topic/player-joined**
  - Kurze Benachrichtigung wenn ein neuer Spieler joint.
  - Payload:
  `{
    "playerId": "string",
    "name": "string",
    "color": "string"
  }`

  ---
* **/queue/errors**
  - Fehlermeldungen — nur an den Sender, nicht an alle.
  - Payload: ErrorMessage

  ---
#### Spielablauf (Sequenz)

  Client                          Server
    |                               |
    |-- /app/join ----------------->|
    |<-- /topic/game (WAITING) -----|
    |                               |
    |-- /app/start-game ----------->|  (wenn ≥2 Spieler)
    |<-- /topic/game (RUNNING) -----|  (mit Startpositionen)
    |                               |
    |-- /app/move ---------------->|
    |     (gültig)                  |
    |<-- /topic/game (neuer State)--|
    |                               |
    |-- /app/move ---------------->|
    |     (ungültig)                |
    |<-- /queue/errors ------------|
    |                               |
    |<-- /topic/game (FINISHED) ---|  (Spielende)

## Protokolle zu Teammeetings
* **02.04 (DO)**: Überblick über unser Way of Work und das Wiki vorgestellt und Fortschritt besprochen.
* **09.04 (DO)**: Die Vorgehensweise über die nächste Woche geplant und Probleme/Fragen besprochen.

## Sprint 1 Erwartungshorizont
* GitHub Projekte, CI-Pipelines, SonarCloud und Quality Gates sind angelegt.
* Die Netzwerkkommunikation funktioniert grundlegend.
* Erste Sketches für das App-UI sind erstellt.
* Erste Kernkomponenten/-Activities der Spielarchitektur sind implementiert.
* Die implementierte Logik ist getestet und erfüllt die SonarCloud Quality Gates.
* Die in Sprint 1 erledigten Tasks/Stories sind im GitHub Board ersichtlich.
* Die für Sprint 2 geplanten Tasks/Stories sind Projektmitgliedern zugeordnet.
* .mailmap file im Projekt-Root Verzeichnis