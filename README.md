
# AKJ Groups Website

This repository contains the full-stack web application for AKJ Groups, including both the frontend (React + Tailwind CSS) and backend (FastAPI).

## Project Structure

- `frontend/` — React app with Tailwind CSS, Radix UI, and custom components
- `backend/` — FastAPI server with MongoDB integration
- `tests/` — Python tests for backend

## Getting Started

### Prerequisites
- Node.js & npm (for frontend)
- Python 3.10+ (for backend)
- MongoDB (local or cloud)

### Frontend Setup
```sh
cd frontend
npm install
npm start
```
Visit [http://localhost:3000](http://localhost:3000) in your browser.

### Backend Setup
```sh
cd backend
pip install -r requirements.txt
uvicorn server:app --reload
```
API runs at [http://localhost:8000](http://localhost:8000)

## Features
- Responsive UI with Radix UI components
- Gallery, Testimonials, Projects, Contact, WhatsApp integration
- RESTful API with FastAPI
- MongoDB database

## Scripts
- Frontend: `npm start`, `npm run build`, `npm test`
- Backend: `uvicorn server:app --reload`, `pytest`

## License
MIT
