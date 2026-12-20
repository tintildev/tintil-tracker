# Tintil Tracker 🎯

Readme in: [English](README.md) | [Deutsch](README.de.md)

Ein universeller, webbasierter Projekt- und Task-Tracker zur Verwaltung von Software-Projekten, Lernzielen, Renovierungsarbeiten und alltäglichen Vorhaben.

## 💡 Idee & Zielsetzung

Ziel von **Tintil Tracker** ist es, eine flexible Plattform zu schaffen, auf der Projekte unterschiedlichster Natur (Dev-Projekte, Heimwerken, Lernen) strukturiert in Phasen und Aufgaben unterteilt und visuell nachverfolgt werden können.

Das Projekt wird im Rahmen eines fokussierten 6-Wochen-Entwicklungszyklus als Full-Stack-Anwendung aufgebaut.
Das wichtigste für mich ist zu lernen, neue Technologien kennen zu lernen und nicht nur stumpf KI Vorschlägen zu folgen.

---

## 🛠 Geplanter Tech Stack

### Backend

- **Java 21+**
- **Spring Boot 4.x** (REST API)
- **Spring Data JPA**
- **H2** (Entwicklung) / **PostgreSQL** (Produktion)
- **Maven**

### Frontend

- **React** (mit Vite)
- **Tailwind CSS** (Utility-First Styling)

---

## Voraussetzungen

### Tools:

- Java Development Kit (JDK 21 oder höher)
- Node.js & npm (Node v20+)

### Backend starten

```bash
./mvnw spring-boot:run
```

Die API ist unter <http://localhost:8085/api/projects> erreichbar.

### Erstes Projekt anlegen

Das Frontend arbeitet aktuell immer mit dem Projekt mit der ID 1. Die H2-Datenbank läuft im Arbeitsspeicher und ist nach jedem Backend-Start leer. Lege deshalb zuerst in einem zweiten Terminal ein Projekt an:

```bash
curl -X POST http://localhost:8085/api/projects \
  -H "Content-Type: application/json" \
  -d '{"title": "Mein erstes Projekt", "description": "Angelegt per cURL", "category": "Software"}'
```

### Frontend starten (React + Vite)

```bash
cd frontend
npm install   # beim ersten Start
npm run dev
```

Die App ist unter <http://localhost:5173> erreichbar.

---

## Architektur & Projektstruktur

Ich entscheide mich in diesem Projekt für ein Backend mit **Schichten-Architektur (Layered Architecture)** zur strikten Trennung von Zuständigkeiten (_Separation of Concerns_). Weg von MVC Architektur hin zu einem modernen Standard.

```text
com.tintil.tintiltracker
├── controller   # REST-Endpunkte & HTTP-Routing (JSON I/O)
├── service      # Geschäftslogik & Validierungen
├── repository   # Datenbankzugriff via Spring Data JPA
└── model        # Datenbank-Entities (Domain Model)
```

### Schichtenmodell:

1. **Controller Layer (`@RestController`):** Nimmt HTTP-Anfragen entgegen, steuert Statuscodes und delegiert an die Service-Schicht.
2. **Service Layer (`@Service`):** Kapselt die reine Geschäftslogik. Unabhängig von HTTP und Datenbankspezifika.
3. **Repository Layer (`@Repository`):** Abstrahiert Datenbankabfragen über JPA/Hibernate.
4. **Model Layer (`@Entity`):** Definiert das objektrelationale Mapping (ORM) für die Datenbanktabellen.

---

### 📑 API-Schnittstellen (Übersicht)

| Methode  | Endpunkt                             | Beschreibung                                                           |
| :------- | :----------------------------------- | :--------------------------------------------------------------------- |
| `GET`    | `/api/projects`                      | Alle Projekte abrufen                                                  |
| `POST`   | `/api/projects`                      | Neues Projekt anlegen                                                  |
| `GET`    | `/api/projects/{id}`                 | Projektdetails & zugehörige Tasks abrufen                              |
| `GET`    | `/api/projects/{id}/tasks`           | Alle Aufgaben eines Projekts abrufen                                   |
| `POST`   | `/api/projects/{id}/tasks`           | Neue Aufgabe zu einem Projekt hinzufügen                               |
| `GET`    | `/api/tasks/{id}`                    | Einzelne Aufgabe abrufen                                               |
| `PATCH`  | `/api/tasks/{id}/status?status=DONE` | Task-Status aktualisieren (`TODO`, `IN_PROGRESS`, `IN_REVIEW`, `DONE`) |
| `DELETE` | `/api/tasks/{id}`                    | Aufgabe löschen                                                        |

---

## 🚀 Roadmap

- [x] Repository-Setup, Lizenz & Dokumentation (Initial)
- [x] Backend API Fundament (Spring Boot Initialisierung)
- [x] Datenmodellierung (Entities: `Project`, `Task`)
- [x] REST Controller & CRUD Endpunkte
- [x] Testen der API-Integration (über cURL)
- [x] Einrichtung des Frontends (React + Vite + Tailwind CSS)
- [x] Integration der Frontend-API (Abrufen von Projekten und Aufgaben aus dem Backend)
- [ ] Optimierung und Absicherung des Backends (Eingabevalidierung `@Valid` und globale Fehlerbehandlung)
- [ ] Dashboard und Kanban-/Aufgabenansichten
- [ ] Bereitstellung und Docker-Containerisierung (Dockerfile und docker-compose)
- [ ] Ausführliche Anwendungsdokumentation und Einrichtungsanleitung

---

## 📜 Lizenz

Dieses Projekt ist unter der [MIT License](LICENSE) lizenziert.
