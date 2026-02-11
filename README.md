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

