# Docker-AWS Collaborative Code Editor

A real-time collaborative code editor built with React, Monaco Editor, and Yjs for synchronization. The application features a Node.js backend with Socket.IO for WebSocket communication and is containerized using Docker for easy deployment to AWS.

## Features

- Real-time collaborative editing with multiple users
- Monaco Editor (same as VS Code) for rich code editing experience
- Yjs for operational transformation and conflict-free replicated data types
- Socket.IO for WebSocket communication
- Docker containerization for easy deployment
- AWS-ready configuration

## Tech Stack

### Frontend
- React 19
- Vite (build tool)
- Monaco Editor
- Tailwind CSS
- Yjs & y-monaco for collaboration
- Socket.IO client

### Backend
- Node.js with Express
- Socket.IO server
- Y-Socket.IO for Yjs integration
- Static file serving

### Infrastructure
- Docker (multi-stage build)
- AWS (deployment target)

## Prerequisites

- Node.js 20+
- Docker
- AWS CLI (for deployment)

## Local Development

### Backend Setup
```bash
cd backend
npm install
npm run dev  # Runs with nodemon for development
```

### Frontend Setup
```bash
cd frontend
npm install
npm run dev  # Starts Vite dev server on http://localhost:5173
```

### Running the Full Application
1. Start the backend server (serves on port 3000)
2. Start the frontend dev server (serves on port 5173)
3. Open multiple browser tabs to `http://localhost:5173?username=<your-name>` to test collaboration

## Docker Build and Run

### Build the Docker Image
```bash
docker build -t collaborative-editor .
```

### Run the Container
```bash
docker run -p 3000:3000 collaborative-editor
```

The application will be available at `http://localhost:3000`

## AWS Deployment

1. Configure AWS credentials (see aws.txt for details)
2. Build and push Docker image to ECR or deploy to ECS/EKS
3. Configure security groups to allow traffic on port 3000

## Usage

1. Access the application in your browser
2. Enter a username in the URL parameter: `?username=yourname`
3. Start typing in the editor - changes will sync in real-time across all connected users
4. See connected users in the user list

## API Endpoints

- `GET /` - Hello world message
- `GET /health` - Health check endpoint

## Project Structure

```
├── backend/          # Node.js Express server
│   ├── server.js     # Main server file
│   ├── package.json  # Backend dependencies
│   └── public/       # Static files (built frontend)
├── frontend/         # React application
│   ├── src/
│   │   ├── main.jsx
│   │   └── app/
│   │       ├── App.jsx
│   │       └── App.css
│   ├── package.json
│   ├── vite.config.js
│   └── index.html
├── Dockerfile        # Multi-stage Docker build
└── aws.txt          # AWS configuration details
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test locally
5. Submit a pull request

## License

ISC