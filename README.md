# Salon Management Backend

A simple Express.js server for the salon management system.

## Prerequisites

- Node.js v18 or higher
- npm (comes with Node.js)

## Installation

1. Clone this repository
2. Run `npm install` to install dependencies

## Running the Server

**Development mode (with auto-restart):**

```bash
npm run dev
```

**Production mode:**

```bash
npm start
```

The server will run on `http://localhost:4000`

## Endpoints

- `GET /` — Returns `{ "ok": true }`
- `GET /health` — Returns `{ "healthy": true }`

## Project Structure

src/
├── index.js # Main server file

## Environment Variables

Create a `.env` file in the root directory with:CopyPublishNode.js + Express + GitHub Setup Guide for Interns
Step 1: Install Required Tools
Before starting, ensure you have all necessary tools installed on your machine.
Node.js (v18+ recommended)

Download from https://nodejs.org/
Verify installation by running in terminal:

node -v
npm -v
Git

Download from https://git-scm.com/
Verify installation:

git --version
Code Editor

Install VS Code or your preferred editor (VS Code: https://code.visualstudio.com/)

API Testing Tool

Install Postman (https://www.postman.com/) or Insomnia (https://insomnia.rest/)
This helps you test API endpoints during development

Step 2: Create Project Folder and Initialize Node Project
Open your terminal and run the following commands:
bashmkdir salon-backend
cd salon-backend
npm init -y
The npm init -y command creates a package.json file with default settings.

Step 3: Install Required Packages
Install the main dependencies:
bashnpm install express dotenv cors
Install development dependencies (with -D flag):
bashnpm install -D nodemon
What each package does:

express — Web framework for creating the server
dotenv — Loads environment variables from a .env file
cors — Allows your frontend to communicate with your backend
nodemon — Automatically restarts the server when you make code changes (development only)

Step 4: Add npm Scripts to Start the Server
Open package.json in your editor. Find the "scripts" section and replace it with:
json"scripts": {
"dev": "nodemon src/index.js",
"start": "node src/index.js",
"test": "echo \"Error: no test specified\" && exit 1"
},

npm run dev — Runs the server with auto-restart during development
npm start — Runs the server normally (for production)

Step 5: Set Up Project Structure
Create the following folder and file structure:
salon-backend/
├── src/
│ └── index.js
├── .gitignore
├── README.md
├── package.json
└── package-lock.json
Create the folders and files:
bashmkdir src
touch src/index.js
touch .gitignore
touch README.md

Step 6: Configure .gitignore
Open .gitignore and add the following lines:
node_modules
.env
This ensures node_modules and your .env file (which may contain secrets) are not pushed to GitHub.

Step 7: Write a Simple Express Server
Open src/index.js and add the following code:
javascriptimport express from 'express';
import dotenv from 'dotenv';
import cors from 'cors';

dotenv.config();

const app = express();
const PORT = process.env.PORT || 4000;

app.use(cors());
app.use(express.json());

// Health check endpoint
app.get('/health', (req, res) => {
res.json({ healthy: true });
});

// Root endpoint
app.get('/', (req, res) => {
res.json({ ok: true });
});

app.listen(PORT, () => {
console.log(`Server running on http://localhost:${PORT}`);
});
Note: If you prefer CommonJS syntax, replace the imports with:
javascriptconst express = require('express');
const dotenv = require('dotenv');
const cors = require('cors');

Step 8: Create .env File
Create a .env file in the root of your project:
bashtouch .env
Add the following to .env:
PORT=4000
Important: Never commit .env to GitHub (it's already in .gitignore). This file should only exist locally and contain secrets/configuration specific to your machine.

Step 9: Test Your Server Locally
Start the development server:
bashnpm run dev
You should see output like:
Server running on http://localhost:4000
Test your endpoints:

Open http://localhost:4000/ in your browser — you should see { "ok": true }
Open http://localhost:4000/health — you should see { "healthy": true }

Alternatively, use Postman or Insomnia to make GET requests to both endpoints.

Step 10: Create a GitHub Repository and Push Code
On GitHub:

Go to https://github.com/new
Name your repository salon-management-backend
Choose Public repo
Click "Create repository"

In your terminal (in the salon-backend folder):
bashgit init
git add .
git commit -m "chore: initial express scaffold"
git branch -M main
git remote add origin <your-repo-url>
git push -u origin main
Replace <your-repo-url> with the URL shown on your GitHub repo page (e.g., https://github.com/Umer-Rafaqat/salon-management-backend.git).

Step 11: Create README.md
Open README.md and add clear instructions for running the project:
markdown# Salon Management Backend

A simple Express.js server for the salon management system.

## Prerequisites

- Node.js v18 or higher
- npm (comes with Node.js)

## Installation

1. Clone this repository
2. Run `npm install` to install dependencies

## Running the Server

**Development mode (with auto-restart):**

```bash
npm run dev
```

**Production mode:**

```bash
npm start
```

The server will run on `http://localhost:4000`

## Endpoints

- `GET /` — Returns `{ "ok": true }`
- `GET /health` — Returns `{ "healthy": true }`

## Project Structure

src/
├── index.js # Main server file

## Environment Variables

Create a `.env` file in the root directory with:
PORT=4000
Note: `.env` is not committed to the repository for security reasons.
