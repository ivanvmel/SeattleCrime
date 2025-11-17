# SeattleCrime

A web application that visualizes and analyzes crime incidents in Seattle using police response data. The application displays crime data geographically and chronologically to help users understand crime patterns in Seattle.

## Technology Stack

- **Backend**: Python Flask
- **Database**: SQLite
- **ORM**: SQLAlchemy
- **Data Source**: Seattle Police Department 911 Incident Response CSV
- **Logging**: Python rotating file handler

## Project Structure

```
SeattleCrime/
├── app.py                          # Flask application entry point
├── README.md                        # Project documentation
├── database/
│   ├── database.py                # SQLAlchemy configuration & engine setup
│   ├── models.py                  # Crime data model definition
│   └── build_database.py          # CSV data import script
└── static/
    ├── index.html                 # Main webpage
    └── favicon.ico                # Website favicon
```

## Database Schema

The application uses a **Crime** table with the following structure:

| Field       | Type        | Notes                    |
|-------------|-------------|--------------------------|
| id          | Integer     | Primary key              |
| description | String(128) | Crime type/description (indexed) |
| date        | Date        | Incident date (indexed)  |
| longitude   | Float       | Geographic coordinate (indexed) |
| latitude    | Float       | Geographic coordinate (indexed) |

Indexed fields enable efficient querying by crime type, date, and geographic location.

## Features

- **Data Import**: Automated CSV parsing and validation
- **Data Validation**: Ensures valid dates, numeric coordinates, and non-null descriptions
- **Batch Processing**: Efficient database insertion in batches of 1000 records
- **Logging**: Rotating file-based logging (10KB max with 1 backup) to `logs/SeattleCrime.log`
- **Static File Serving**: Serves HTML, CSS, and JavaScript from the static directory
- **Database Management**: Scoped session management with SQLAlchemy

## Setup

1. Install dependencies:
   ```bash
   pip install flask sqlalchemy
   ```

2. Import crime data:
   ```bash
   python database/build_database.py
   ```
   Note: Requires `Seattle_Police_Department_911_Incident_Response.csv` in the project directory

3. Run the application:
   ```bash
   python app.py
   ```

## Data Format

The application expects CSV data with the following format:
- **Date**: `MM/DD/YYYY HH:MM:SS AM/PM`
- **Latitude**: Numeric coordinate
- **Longitude**: Numeric coordinate
- **Description**: Text description of the incident

## Development Status

Currently implemented:
- Flask web server with logging
- SQLAlchemy ORM with Crime model
- CSV data import with validation
- Static file serving

In development:
- Frontend visualization components
- Interactive crime mapping
- Data filtering and search capabilities

## License

This project uses public data from the Seattle Police Department.
