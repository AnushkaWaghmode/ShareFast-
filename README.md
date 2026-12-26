# ShareFast

**Fast. Simple. Across devices.**

ShareFast is a browser-based file-sharing application designed to enable seamless file transfers between devices through temporary sharing rooms. It combines a React frontend with a Java Spring Boot backend to provide room-based collaboration, file management, and real-time communication.

The project focuses on building a reliable full-stack system with well-defined APIs, secure file handling, persistent metadata, and real-time event-driven communication.

> **Project status:** Under active development.

---

## 1. Core Capabilities

| Capability | Description |
|---|---|
| Room Management | Create and join temporary file-sharing rooms using unique room codes. |
| Multi-device Connectivity | Connect multiple browser sessions to a shared room. |
| File Sharing | Upload and download files across connected devices. |
| Real-time Communication | Receive participant and file-transfer updates through WebSockets. |
| Transfer Management | Track file metadata, transfer status, and progress. |
| Access Control | Validate room membership and authorize file operations. |
| Responsive Interface | Provide a consistent experience across desktop and mobile devices. |

## 2. System Architecture

ShareFast follows a client-server architecture with a separation between presentation, application logic, persistence, and file storage.

```text
                  CLIENT LAYER
          ┌─────────────────────────┐
          │                         │
          │     React Application   │
          │                         │
          └────────────┬────────────┘
                       │
              REST API / WebSocket
                       │
                       ▼
                 APPLICATION LAYER
          ┌─────────────────────────┐
          │                         │
          │      Spring Boot        │
          │                         │
          │  Controllers            │
          │  Services               │
          │  Repositories           │
          │  WebSocket Handlers     │
          │  Security               │
          │                         │
          └───────────┬─────────────┘
                      │
             ┌────────┴─────────┐
             │                  │
             ▼                  ▼
       DATA LAYER         FILE STORAGE
    ┌──────────────┐    ┌──────────────┐
    │              │    │              │
    │ MongoDB      │    │ File System  │
    │ Atlas        │    │ / Storage    │
    │              │    │              │
    └──────────────┘    └──────────────┘
```

### Architectural Responsibilities

- **Frontend:** Handles user interactions, room management, file selection, and transfer status.
- **REST API:** Handles room operations, file uploads, downloads, and metadata retrieval.
- **Service Layer:** Encapsulates business logic and application workflows.
- **Repository Layer:** Manages persistence through Spring Data MongoDB.
- **WebSocket Layer:** Handles real-time room events and participant presence.
- **File Storage:** Stores file contents independently of database metadata.

### File Transfer Strategy

The initial implementation uses server-relayed file transfers:

1. The sender uploads a file to the backend.
2. The backend validates and stores the file.
3. File metadata is persisted in MongoDB.
4. Connected room participants receive a real-time notification.
5. Authorized receivers download the file through the backend.

Direct peer-to-peer transfer using WebRTC is a potential future architectural enhancement.

---

## 3. Technology Stack

| Category | Technology |
|---|---|
| Frontend | React.js |
| Build Tool | Vite |
| Backend Language | Java 21 |
| Backend Framework | Spring Boot |
| Build & Dependency Management | Maven |
| API Architecture | REST |
| Real-time Communication | Spring WebSocket |
| Database | MongoDB Atlas |
| Data Access | Spring Data MongoDB |
| Security | Spring Security |
| Validation | Jakarta Bean Validation |
| Testing | JUnit 5, Mockito |
| API Documentation | OpenAPI / Swagger |
| Version Control | Git, GitHub |

---

## 4. Project Structure

```text
ShareFast/
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── hooks/
│   │   ├── services/
│   │   ├── context/
│   │   └── utils/
│   ├── package.json
│   └── vite.config.js
│
├── backend/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/sharefast/
│   │   │   │   ├── config/
│   │   │   │   ├── controller/
│   │   │   │   ├── service/
│   │   │   │   ├── repository/
│   │   │   │   ├── model/
│   │   │   │   ├── dto/
│   │   │   │   ├── security/
│   │   │   │   ├── websocket/
│   │   │   │   └── exception/
│   │   │   └── resources/
│   │   │       └── application.properties
│   │   └── test/
│   └── pom.xml
│
├── .gitignore
└── README.md
```

---

## 5. Getting Started

### Prerequisites

- Java Development Kit (JDK) 21
- Node.js and npm
- MongoDB Atlas account
- Git

### Clone the Repository

```bash
git clone https://github.com/AnushkaWaghmode/ShareFast.git

cd ShareFast
```

### Backend Setup

Navigate to the backend directory:

```bash
cd backend
```

Configure the MongoDB connection using an environment variable:

```env
MONGODB_URI=your_mongodb_connection_string
```

Do not commit database credentials or environment files.

Start the Spring Boot application:

**Windows**

```powershell
.\mvnw.cmd spring-boot:run
```

**Linux / macOS**

```bash
./mvnw spring-boot:run
```

Backend base URL:

```text
http://localhost:8080
```

### Frontend Setup

Open a separate terminal:

```bash
cd frontend
npm install
npm run dev
```

Frontend development URL:

```text
http://localhost:5173
```

---

## 6. API Design

The application exposes REST endpoints for room and file operations.

| Method | Endpoint | Responsibility |
|---|---|---|
| GET | `/api/health` | Application health check |
| POST | `/api/rooms` | Create a room |
| POST | `/api/rooms/join` | Join an existing room |
| GET | `/api/rooms/{roomId}` | Retrieve room details |
| GET | `/api/rooms/{roomId}/files` | Retrieve shared files |
| POST | `/api/rooms/{roomId}/files` | Upload files |
| GET | `/api/files/{fileId}/download` | Download a file |
| DELETE | `/api/files/{fileId}` | Delete a shared file |

Real-time events will be handled separately through WebSocket connections.

*This API specification represents the planned interface and will be updated as endpoints are implemented.*

---

## 7. Engineering Considerations

### Security
- Validate room membership before granting access to room resources.
- Use unpredictable room identifiers and appropriate access tokens.
- Validate uploaded file size, names, and content types.
- Prevent path traversal and unsafe file access.
- Keep credentials and environment-specific configuration outside source control.
- Apply appropriate rate limits and request validation.

### Reliability
- Handle disconnected participants and expired rooms.
- Implement centralized exception handling.
- Prevent unauthorized downloads.
- Handle incomplete or failed transfers.
- Maintain consistency between stored files and their metadata.

### Performance
- Use streaming-based file handling rather than loading large files entirely into memory.
- Separate file storage from metadata persistence.
- Use asynchronous event notifications where appropriate.
- Design the system to support multiple concurrent rooms.

---

## 8. Testing Strategy

The backend testing strategy will cover:

- Unit testing of service-layer business logic.
- Controller testing for REST API behavior.
- Repository integration testing.
- Room creation and membership validation.
- File upload and download workflows.
- WebSocket connection and event handling.
- Error handling and authorization scenarios.

**Testing tools:** JUnit 5, Mockito, and Spring Boot Test.

---

## 9. Development Roadmap

- [ ] Initialize Spring Boot application.
- [ ] Configure MongoDB Atlas integration.
- [ ] Implement application health endpoint.
- [ ] Design room and participant data models.
- [ ] Implement room creation and joining APIs.
- [ ] Develop React application interface.
- [ ] Integrate WebSocket communication.
- [ ] Implement file upload and download.
- [ ] Add room-level access control.
- [ ] Implement transfer status and progress tracking.
- [ ] Add validation and centralized exception handling.
- [ ] Write automated backend tests.
- [ ] Integrate API documentation.
- [ ] Deploy the application.
- [ ] Evaluate WebRTC-based peer-to-peer transfers.

---

## 10. Design Principles

ShareFast is being developed around the following engineering principles:

- **Separation of concerns:** Clear boundaries between controllers, services, repositories, and infrastructure.
- **Maintainability:** Modular code organization and consistent API contracts.
- **Security by design:** Access validation and safe file handling throughout the application.
- **Scalability:** Architecture designed to accommodate concurrent rooms and file transfers.
- **Testability:** Business logic structured for independent testing.
- **User-centric design:** Minimal friction in connecting devices and transferring files.

---

## 11. Project Information

**Project:** ShareFast  
**Category:** Full-Stack Web Application  
**Development Status:** In Progress  
**Backend:** Java 21, Spring Boot  
**Frontend:** React.js  
**Database:** MongoDB Atlas  
