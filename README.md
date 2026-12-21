# Bento

The Bento framework in one repository.

| App           | Folder                                   | Port | README                                 |
| ------------- | ---------------------------------------- | ---- | -------------------------------------- |
| Frontend      | [apps/frontend](apps/frontend)           | 3010 | [README](apps/frontend/README.md)      |
| Backend       | [apps/backend](apps/backend)             | 8080 | [README](apps/backend/README.md)       |
| Backend Core  | [apps/backend-core](apps/backend-core)   | -    | [README](apps/backend-core/README.md)  |
| Auth          | [apps/auth](apps/auth)                   | 4010 | [README](apps/auth/README.md)          |
| Files         | [apps/files](apps/files)                 | 4000 | [README](apps/files/README.md)         |
| Event Logging | [apps/event-logging](apps/event-logging) | -    | [README](apps/event-logging/README.md) |

## Prerequisites

- Node 16 and npm 8
- Java 17 and Maven
- Neo4j (backend, auth, files)
- MySQL (auth)
- OpenSearch (backend)

## Setup

```bash
git clone https://github.com/CBIIT/bento-m.git
cd bento-m
```

The backend reaches `apps/backend-core` through a symlink. Auth and files reach `apps/event-logging` the same way.

## Running

### Frontend

```bash
cd apps/frontend
npm install
npx lerna run start
```

### Backend

```bash
cd apps/backend
cp src/main/resources/application_local.properties src/main/resources/application.properties
mvn spring-boot:run
```

### Auth

```bash
cd apps/auth
cp .env-template .env
npm install
npm install --prefix ../event-logging
```

Set these in `.env`, then run `npm start`:

```bash
NEO4J_URI=bolt://localhost:7687
NEO4J_USER=neo4j
NEO4J_PASSWORD=your-password
```

### Files

```bash
cd apps/files
cp config.env.example .env
npm install
npm install --prefix ../event-logging
npm start
```

