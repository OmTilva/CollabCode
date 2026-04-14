# Docker-AWS Collaborative Code Editor Documentation

## Project Overview

Docker-AWS is a real-time collaborative code editor built with React, Monaco Editor, Yjs, and Socket.IO. The application includes:

- A Node.js backend using Express and Socket.IO
- A React + Vite frontend with Monaco Editor integration
- Yjs synchronization via `y-socket.io` and `y-monaco`
- Docker multi-stage build for container deployment
- AWS-ready deployment patterns

## Architecture

### Frontend

The frontend is a Vite-powered React application.

- Entry point: `frontend/src/main.jsx`
- Main component: `frontend/src/app/App.jsx`
- Styling: `frontend/src/app/App.css`
- Uses `@monaco-editor/react` for the editor UI
- Uses `yjs` and `y-monaco` for collaborative editor state management
- Connects to the backend via Socket.IO client

### Backend

The backend is an Express server that serves static files and exposes real-time collaboration using Socket.IO.

- Main file: `backend/server.js`
- Serves static frontend assets from `backend/public`
- Provides health endpoints:
  - `GET /` returns a simple JSON payload
  - `GET /health` returns status `ok`
- Runs Socket.IO with `YSocketIO` to share Yjs document updates between clients

### Docker

The project includes a Dockerfile with two stages:

1. Build the frontend inside `node:20-alpine`
2. Build the backend and copy the built frontend into `backend/public`

This allows the final container to serve the complete app from the backend.

## Prerequisites

- Node.js 20+
- npm
- Docker (for container build/run)

## Local Development Setup

### Backend

```powershell
cd d:\Docker-AWS\backend
npm install
npm run dev
```

This starts the backend on `http://localhost:3000`.

### Frontend

```powershell
cd d:\Docker-AWS\frontend
npm install
npm run dev
```

This starts the Vite frontend server, usually on `http://localhost:5173`.

### Run the Full App

1. Start the backend server.
2. Start the frontend server.
3. Open the browser at `http://localhost:5173`.
4. Use `?username=yourname` to join as a collaborator, for example:

```text
http://localhost:5173?username=alice
```

## Docker Build and Run

### Build the Docker image

```powershell
cd d:\Docker-AWS
docker build -t collaborative-editor .
```

### Run the container

```powershell
docker run -p 3000:3000 collaborative-editor
```

Open `http://localhost:3000` to access the app.

## Deployment Notes

- The Dockerfile builds frontend assets and places them into `backend/public`
- The backend serves the built app statically
- For AWS deployment, push the Docker image to ECR and deploy to ECS/EKS
- Ensure port `3000` is open in security groups or load balancer settings

## File Structure

```
Dockerfile
PROJECT_DOCUMENTATION.md
README.md
aws.txt
backend/
  server.js
  package.json
  public/            # built frontend assets when using Docker
frontend/
  package.json
  vite.config.js
  index.html
  src/
    main.jsx
    app/
      App.jsx
      App.css
```

## How Collaboration Works

- Each browser client connects to the backend via Socket.IO
- The backend wraps Socket.IO with `YSocketIO`
- The editor state is synchronized using Yjs documents
- Multiple clients can edit the same document in real time

## API Endpoints

- `GET /` - returns a JSON hello-world response
- `GET /health` - returns a JSON status check

## Notes

- The backend is configured to allow CORS from any origin for Socket.IO
- The app uses plain static serving for the built frontend in production
- Frontend dev mode and backend dev mode run separately for local development
