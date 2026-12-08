# Campus Notice Board

## Project Overview

Campus Notice Board is a lightweight REST API that helps
students view announcements from different campus clubs
in one place.

## Tech Stack

- Node.js
- JavaScript
- Node.js HTTP module
- Node.js built-in test runner
- Git and GitHub

## Prerequisites

- Node.js 18 or later
- npm
- Git

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/dinesh8999/repo-rescue-dinesh8999.git
cd repo-rescue-dinesh8999
git checkout chore/repo-rescue
```

### 2. Install dependencies

```bash
npm install
```

### 3. Environment configuration

Create a local environment file if one is not present:

```bash
cp .env.example .env
```

| Variable | Description |
| --- | --- |
| PORT | Server port; defaults to 3000 |
| ADMIN_API_KEY | Reserved setting, not used by the current app |
| DB_PASSWORD | Reserved setting, not used by the current app |

The current application does not automatically load .env.
It uses the PORT environment variable or defaults to 3000.
No API key or database password is required to run it.

Never commit real credentials or the .env file.

### 4. Run the application

```bash
npm start
```

The server runs at:

http://localhost:3000

To stop the server, press Ctrl+C.

## API Endpoints

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | /health | Returns application health status |
| GET | /notices | Returns all campus club notices |

Open these URLs in your browser:

- http://localhost:3000/health
- http://localhost:3000/notices

## Run Tests

```bash
npm test
```

The automated test verifies that the application
contains at least one campus notice.

## Architecture

The application uses the built-in Node.js HTTP module.
Incoming requests are handled by src/server.js, which
returns JSON responses for the health and notices endpoints.
Notices are currently stored in memory.

## Project Structure

```text
.
├── .github/
│   └── pull_request_template.md
├── docs/
│   ├── PRD.md
│   └── PROBLEM_STATEMENT.md
├── src/
│   └── server.js
├── tests/
│   └── notices.test.js
├── .env.example
├── .gitignore
├── package.json
├── package-lock.json
└── README.md
```

## Project Documentation

- [Product Requirements Document](docs/PRD.md)
- [Problem Statement](docs/PROBLEM_STATEMENT.md)

## License

MIT
