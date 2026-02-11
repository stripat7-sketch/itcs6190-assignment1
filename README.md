# ITCS6190 Assignment 1: Two-Container Docker Stack

## Overview
This project runs a PostgreSQL database and Python application in Docker containers. The Python app connects to the database, queries trip data from a `trips` table, computes statistics (total trips, average fare by city, top N longest trips), and outputs results as JSON to both the console and a file.

## Prerequisites
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) (includes Docker Engine and Docker Compose)
- Git (optional, for cloning)
- Terminal/Command Prompt

## Quick Start

### 1. Clone and Navigate
```bash
git clone https://github.com/yourusername/itcs6190-assignment1.git
cd itcs6190-assignment1
```
### 2. Build and Run Everything
```bash
make all
```
### 3. View Results
Check the console output or open out/summary.json.

### 4. Stop and Clean
```bash
docker compose down -v
rm -rf out
```
## Troubleshooting
### 1."Port 5432 already in use"
Solution: Change the port mapping in docker-compose.yml:
```yaml
db:
  ports:
    - "5433:5432"  # Map host port 5433 to container 5432
```
Update app environment: DB_PORT: 5432 (container port stays same)

### 2."Permission denied" on out/ directory
Solution: Ensure directory exists with proper permissions:
```bash
mkdir -p out
chmod 755 out
```
### 3."Waiting for database..." (connection retries)
Solution: The app retries 10 times. If it fails:
```bash
# Check database logs
docker compose logs db

# Increase retries in main.py
def connect_with_retry(retries=20, delay=3):
```
## Expected Output
```text
=== Summary ===
{
  "total_trips": 6,
  "avg_fare_by_city": [
    {"city": "Charlotte", "avg_fare": 16.25},
    {"city": "New York", "avg_fare": 19.0},
    {"city": "San Francisco", "avg_fare": 20.25}
  ],
  "top_by_minutes": [
    {"city": "San Francisco", "minutes": 28, "fare": 29.3},
    {"city": "New York", "minutes": 26, "fare": 27.1},
    {"city": "Charlotte", "minutes": 21, "fare": 20.0},
    {"city": "San Francisco", "minutes": 11, "fare": 11.2},
    {"city": "Charlotte", "minutes": 12, "fare": 12.5}
  ]
}
```




