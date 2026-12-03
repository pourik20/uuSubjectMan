# uuSubjectMan

A university study-programme management app: study programmes, subjects, topics and study materials in one place. Students browse the curriculum, and administrators manage it through a built-in CMS.

Built as a semester project at **Unicorn University** on the Unicorn **uuApp** framework (Node.js server + UU5/React client), with MongoDB for data and binary file storage.

## Features

- **Programme overview**: list of study programmes, each with its subjects split into *obligatory*, *selective* and *obligatory-selective*
- **Subject detail**: credits, degree (Bc./Mgr.), language, goal, supervisor, and the subject's topics
- **Study materials**: each topic holds content, either as a link (URI) or an uploaded file (stored in a binary store, downloadable from the app)
- **CMS for administrators**: full create / update / delete for programmes, subjects, topics and content through modal forms
- **Role-based access**: write operations are limited to the `Executives` profile, and the CMS route is only shown to authorised users
- **Localisation**: Czech and English UI (LSI)

## Tech stack

| Layer | Technologies |
| --- | --- |
| Client (`uun_subjectMan_maing01-hi`) | React, UU5 g05 (uu5g05-elements, uu5g05-forms), uu_plus4u5g02, uu5tiles |
| Server (`uun_subjectMan_maing01-server`) | Node.js, uu_appg01_server, uu_appg01_binarystore |
| Database | MongoDB (separate stores for data and binary files) |
| Tooling | uu_appg01_devkit, Docker Compose (local MongoDB), Insomnia (API testing), Jest |

## Architecture

The server follows the layered uuApp structure:

```
app/
├── api/
│   ├── controllers/       # HTTP entry points per entity
│   ├── validation_types/  # input (dtoIn) validation schemas
│   └── errors/            # typed errors per use case
├── abl/                   # application business logic
├── dao/                   # MongoDB data access (incl. binary store)
└── config/                # use-case mappings and profile permissions
```

The client separates data and UI: **providers** (`src/bricks/providers`) load and mutate data through React context, and **visual components** (`home`, `programme`, `subject`, `cms`, `modals`) only render it.

### Data model

```
Programme ──< Subject (grouped by type) ──< Topic ──< Content (URI or binary file)
```

### API (use cases)

| Entity | Commands |
| --- | --- |
| `programme` | `create`, `getById`, `list`, `update`, `delete` |
| `subject` | `create`, `get`, `list`, `update`, `delete`, `listContent` |
| `topic` | `create`, `get`, `list`, `update`, `delete` |
| `content` | `create`, `get`, `getBinaryData`, `list`, `update`, `delete` |

Every input is validated against a schema in `validation_types`, and access to every command is defined in `app/config/profiles.json`.

## Running locally

Requirements: Node.js, Docker, and access to the uuApp npm registry (the uu_* packages are distributed by Unicorn).

```bash
# 1. Start MongoDB
docker compose -f dokcercompose.yaml up -d

# 2. Server: set the connection strings in env/development.json, then
cd uun_subjectMan_maing01-server
npm install
npm start

# 3. Client
cd ../uun_subjectMan_maing01-hi
npm install
npm start
```

Sample API requests for Insomnia are in `uun_subjectMan_maing01-server/test/insomnia`.

---

School project · Unicorn University
