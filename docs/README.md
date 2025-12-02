# How to Run the Project

## Quick Start Guide

### 1. Install Python Dependencies

**Important:** You must install the required Python packages before running the application.

```bash
# Navigate to the project directory
cd /Users/jarifhossain/Desktop/HealthClubManagmentSystem

# Create a virtual environment (if not already created)
python3 -m venv venv

# Activate the virtual environment
source venv/bin/activate

# Upgrade pip
pip3 install --upgrade pip

# Install required dependencies
pip3 install psycopg2-binary
```

### 2. Set Up the Database

1. **Launch pgAdmin 4** and connect to your PostgreSQL server

2. **Create the Database**:
   - Right-click on "Databases" → "Create" → "Database"
   - Name it: `comp3005FinalProject` (or update the name in `app/db.py`)

3. **Run SQL Scripts** using the Query Tool:
   - Open the query tool for the database you just created
   - Run `sql/DDL.sql` first - Creates all required tables, views, triggers, and indexes
   - Then run `sql/DML.sql` - Populates the database with initial sample data

### 3. Configure Database Connection

Update the database connection settings in `app/db.py` to match your PostgreSQL setup:

```python
conn = psycopg2.connect(
    host="localhost",              # Your PostgreSQL host
    database="comp3005FinalProject", # Your database name
    user="postgres",                # Your PostgreSQL username
    password="postgres",             # Your PostgreSQL password (UPDATE THIS!)
    port="5432"                     # Your PostgreSQL port
)
```

### 4. Run the Application

```bash
# Make sure you're in the project directory
cd /Users/jarifhossain/Desktop/HealthClubManagmentSystem

# Activate virtual environment (if not already activated)
source venv/bin/activate

# Navigate to app directory
cd app

# Run the application
python3 ./main.py
```

Enjoy managing your Health fitness club!

## Troubleshooting

- **Connection Error**: Check that PostgreSQL is running and credentials in `app/db.py` are correct
- **Module Not Found**: Make sure you've installed dependencies: `pip3 install psycopg2-binary` and activated the virtual environment
- **Database Error**: Ensure you've run both `DDL.sql` and `DML.sql` in pgAdmin

## Video Link
- https://youtu.be/5SMC_Q-qLto 
