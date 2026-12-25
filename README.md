# Rubik's Cube Record Book

A lightweight Node.js + Express web application for logging and tracking Rubik's Cube solve times across multiple cube sizes, with automatic statistics calculation and JSON file persistence.

## Features

- **Multi-Cube Support:** Track solve records across 2x2, 3x3, 4x4, and 5x5 cubes.
- **Smart Time Input & Formatting:** Enter minutes and seconds separately; automatically formats times as `X min Y sec` (≥ 60s) or seconds (< 60s).
- **Performance Insights:** Highlights the top 5 fastest solves and computes both the **latest 5-solve average** and **best consecutive 5-solve average**.
- **Auto-Save & Persistence:** Automatically syncs records to the server (`record.json`) every 10 seconds and reloads on page refresh, alongside manual save/load support.

## Tech Stack

- **Backend:** Node.js, Express, `body-parser`, JSON file storage
- **Frontend:** Vanilla HTML5, CSS3, JavaScript

## Project Structure

```text
Rubix-s-Cube-Record-Book/
├── index.html     # Front-end web application
├── server.js      # Express server with GET/POST /record.json endpoints
├── package.json   # Node.js dependencies
└── README.md
```

## API Endpoints

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/record.json` | Load saved solve records (returns default empty structure if file does not exist) |
| `POST` | `/record.json` | Persist updated solve records to `record.json` |

## Run Locally

### Prerequisites
- [Node.js](https://nodejs.org/) (v16+ recommended)

### Setup

```bash
git clone https://github.com/jerrylin1020/Rubix-s-Cube-Record-Book.git
cd Rubix-s-Cube-Record-Book
npm install
node server.js
```

The server starts at `http://localhost:8080` (configurable via the `PORT` environment variable).
