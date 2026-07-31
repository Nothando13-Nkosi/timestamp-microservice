# Timestamp Microservice

A freeCodeCamp backend project — a REST API that converts dates and Unix timestamps.

## Stack
- Node.js + Express
- No database; no authentication

## Running the app
```
PORT=5000 node index.js
```
The workflow "Start application" is already configured and runs this automatically.

## API

### `GET /api/:date?`
Returns the Unix timestamp (ms) and UTC string for the given date.

| Input | Example |
|-------|---------|
| Unix timestamp (ms) | `/api/1451001600000` |
| Date string | `/api/2015-12-25` |
| Empty (current time) | `/api` |

**Response:**
```json
{ "unix": 1451001600000, "utc": "Fri, 25 Dec 2015 00:00:00 GMT" }
```

**Invalid date:**
```json
{ "error": "Invalid Date" }
```

## User preferences
