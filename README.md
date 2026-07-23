# Death Registration System

A comprehensive death registration system built with ASP.NET Core (backend) and React (frontend).

## Tech Stack
- **Backend**: ASP.NET Core Web API
- **Database**: SQL Server
- **Frontend**: React with modern JavaScript
- **ORM**: Entity Framework Core

## Project Structure
```
death-registration/
├── Backend/
│   ├── Controllers/
│   ├── Models/
│   ├── Data/
│   ├── DTOs/
│   └── appsettings.json
├── Frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── services/
│   │   └── pages/
│   └── package.json
└── README.md
```

## 🚀 Quick Start

### Running on This Machine
1. Run `start.bat` to start both servers
2. Access the app at http://localhost:3000

### Running on Another Device
📖 **See [DEPLOYMENT_GUIDE.md](DEPLOYMENT_GUIDE.md) for complete deployment instructions**

**Quick Setup:**
1. Copy the entire `death registration` folder to the new device
2. Run `setup-new-device.bat` (automated setup)
3. Run `start.bat` (start the application)
4. For network access, run `configure-network.bat`

## Setup Instructions

### Backend Setup
1. Navigate to `Backend/` folder
2. Update `appsettings.json` with your SQL Server connection string
3. Run migrations: `dotnet ef database update`
4. Start the API: `dotnet run`

### Frontend Setup
1. Navigate to `Frontend/` folder
2. Install dependencies: `npm install`
3. Start the development server: `npm start`

## Features
- Register new death records
- View all death registrations
- Search and filter records
- Update existing records
- Generate death certificates

## API Endpoints
- `GET /api/deathregistrations` - Get all records
- `GET /api/deathregistrations/{id}` - Get specific record
- `POST /api/deathregistrations` - Create new record
- `PUT /api/deathregistrations/{id}` - Update record
- `DELETE /api/deathregistrations/{id}` - Delete record
