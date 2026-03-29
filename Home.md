# 🛡️ Willkommen beim Projekt HexaBrawl

Dies ist die zentrale Dokumentation für unser Software Engineering 2 Projekt. Hier findest du alle Informationen zum way of work, dem Tech-Stack und unserem Fortschritt.

### 🚀 Schnellzugriff
*   **[Milestones übersicht](https://github.com/STEFANLEGAT2002/server/milestones)**  
    *(Hier findest du unsere Milestones und Ziele für die Sprints)*
*   **[Zum Scrum Board](https://github.com/users/STEFANLEGAT2002/projects/1)**  
    *(Unser aktiver Arbeitsstatus und Ticket-Verwaltung)*


### 📦 Repositories
Unser Projekt ist in ein **Frontend** (Android App) und ein **Backend** (Spring Boot Server) unterteilt:
*   **Backend:** [stefanlegat2002/server](https://github.com/STEFANLEGAT2002/server)
*   **Frontend:** [stefanlegat2002/client](https://github.com/STEFANLEGAT2002/app) 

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

### Backend (Server)
* **Sprache:** Kotlin
* **Framework:** Spring Boot 3.x
* **Echtzeit:** Spring WebSocket (STOMP Broker)
* **Datenbank:** PostgreSQL (Spring Data JPA)

### DevOps & Quality
* **CI/CD:** GitHub Actions (Automated Build & Test)
* **Code Quality:** SonarCloud Integration (Quality Gates)
* **VCS:** Git (Feature-Branch Workflow)



## Sprint 1 Erwartungshorizont
* GitHub Projekte, CI-Pipelines, SonarCloud und Quality Gates sind angelegt.
* Die Netzwerkkommunikation funktioniert grundlegend.
* Erste Sketches für das App-UI sind erstellt.
* Erste Kernkomponenten/-Activities der Spielarchitektur sind implementiert.
* Die implementierte Logik ist getestet und erfüllt die SonarCloud Quality Gates.
* Die in Sprint 1 erledigten Tasks/Stories sind im GitHub Board ersichtlich.
* Die für Sprint 2 geplanten Tasks/Stories sind Projektmitgliedern zugeordnet.
* .mailmap file im Projekt-Root Verzeichnis