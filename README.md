# Dallas Environmental Reports Logger

An interactive map application for logging and managing environmental reports in Dallas. Uses Leaflet.js for the frontend map interface and Express for the backend API.

## Setup & Running

1. Install backend dependencies:
```powershell
cd dallas_reports\backend
npm install
```

2. Configure environment variables:
- Copy `.env.example` to `.env`
- Set your admin credentials (defaults if not set):
  ```
  ADMIN_USERNAME=admin
  ADMIN_PASSWORD=reports123
  ```

3. Start the server:
```powershell
node index.js
```

4. Access the application:
- Create a report: http://localhost:4000/dallas_leaflet.html
- Map View: http://localhost:4000/reports/environmental
- Admin Interface: http://localhost:4000/admin

## Features

### Public Map Interface
- Click anywhere to log an environmental report
- Choose from categories: Water, Trees, Trash, Dead Animal
- View all reported incidents on the map
- Automatic geolocation of clicks

### Admin Interface
Accessible at `/admin` with basic authentication:
- View all reports in a sortable table
- Filter by:
  - Report type
  - Date range
- Actions:
  - Delete individual reports
  - Clear all data (with confirmation)
  - Export data as CSV
  - Logout option

## Authentication
The admin interface is protected with Basic Authentication:
- Default credentials (if not set in .env):
  - Username: `admin`
  - Password: `reports123`
- To change credentials:
  1. Edit `.env` file
  2. Set `ADMIN_USERNAME` and `ADMIN_PASSWORD`
  3. Restart the server

## API Endpoints

### Public Endpoints
- `GET /reports/environmental` - View the map interface
- `POST /clicks` - Create a new report

### Protected Endpoints (requires authentication)
- `GET /admin` - Admin interface
- `GET /clicks/export.csv` - Download all data as CSV
- `GET /clicks.json` - Get all data as JSON
- `DELETE /clicks` - Clear all data
- `DELETE /clicks/item?ts=TIMESTAMP` - Delete a specific report

## Technical Notes
- Server runs on port 4000 by default (configurable via `PORT` env var)
- Data stored in `clicks.jsonl` (JSON Lines format)
- Uses Basic Auth for admin access
- CORS enabled for local development
"# ClearCity" 
