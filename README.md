# fullstack-docker-app

Project scaffold containing a React frontend and Node/Express backend (Postgres). This repository contains the initial files and project structure only.

Folder structure

fullstack-docker-app/
├── backend/
│   ├── app.js
│   └── package.json
├── frontend/
│   ├── package.json
│   └── src/
│       └── App.js
├── db-data/  # For database volume (empty)
├── docker-compose.yml # Top-level version info only
├── .env # Empty (for future use)
└── README.md

How to run locally (development)

1. Backend

- Change into `backend/` and install dependencies:

```
cd backend
npm install
npm start
```

2. Frontend

- Change into `frontend/` and install dependencies:

```
cd frontend
npm install
npm start
```

The frontend `package.json` contains a proxy pointing to `http://localhost:5000` so requests to `/api` will be forwarded to the backend during development.

Git

- This project has been initialized as a local git repository with an initial commit. To publish it to GitHub, create a remote repository and run:

```
git remote add origin <your-git-url>
git push -u origin main
```

Notes

- `db-data/` is left empty on purpose to serve as a folder for Postgres data when wiring docker-compose.
- `docker-compose.yml`, Dockerfiles and `.env` are intentionally minimal/empty per instructions and can be expanded later.
