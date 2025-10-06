# Product ETL Database Pipeline

## Project Overview
Advanced ETL pipeline for product data analysis with comprehensive database operations.

## Quick Setup
```bash
# Clone and setup
git clone https://github.com/YOUR-USERNAME/product-etl-database.git
cd product-etl-database

# Create virtual environment
python3 -m venv .venv
source .venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Run pipeline
python3 product_pipeline.py
```

## Features
- Product data extraction and processing
- Advanced pandas transformations
- SQLite database operations
- Business analytics queries

## Requirements
- Python 3.8+
- pandas
- requests
- python-dotenv
- sqlite3

## Project Structure
```
product-etl-database/
├── product_pipeline.py    # Main ETL script
├── utilities/
│   ├── __init__.py
│   └── camel_to_snake.py  # Column name converter
├── requirements.txt       # Dependencies
└── README.md             # This file
```

## Database Output
- File: Generated SQLite database
- View with SQLite Viewer in VS Code