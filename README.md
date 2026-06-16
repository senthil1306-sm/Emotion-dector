# AuraPlay - Emotion-Based Music Player

A full-stack web application that dynamically curates a music playlist based on the user's emotional state, expressed in English or Tamil.

### Overview
This project contains a Node.js/Express backend (`/server`) and a React/Vite frontend (`/client`).

## Setup Instructions

### 1. Backend Setup
1. Navigate to the `server` directory: `cd server`
2. Install dependencies: `npm install`
3. Check the `.env` file in the `/server` folder. Ensure you have a running local MongoDB instance on port 27017, or replace `MONGO_URI` with your own MongoDB Atlas connection string.
4. Start the backend development server: `npm run dev` (Runs on `http://localhost:5000`)

### 2. Frontend Setup
1. Open a new terminal and navigate to the `client` directory: `cd client`
2. Install dependencies: `npm install`
3. Start the frontend Vite server: `npm run dev`
4. The application will normally be available at `http://localhost:3000` (or whichever port Vite allocates).

## Features Implemented
- **Emotion Analysis:** A controller parses input for Happy, Sad, Angry, and Relaxed keywords in English and Tamil.
- **Authentication:** JWT-based signup and login system.
- **Music Player:** Sticky bottom player context with global play/pause logic.
- **Dashboard Data:** Recharts integration showing a bar chart of the user's analyzed emotional history.
- **Theming:** Full native Dark/Light mode toggle utilizing CSS variables.

## Deployment Notes
- `client` can be deployed directly to Vercel (push to GitHub, import project, select Vite preset).
- `server` can be deployed on Render or Railway. Make sure to define the Environment Variables (`MONGO_URI`, `JWT_SECRET`, `PORT`) in the hosting environment.
