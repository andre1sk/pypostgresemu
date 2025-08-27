# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

PyPostgresEmu is a PostgreSQL emulator written in Python. The project uses SQLGlot for SQL parsing and transpilation.

## Development Environment

### Python Version
- Requires Python >= 3.13

### Package Management
This project uses Poetry for dependency management. All dependency operations should be done through Poetry.

### Key Dependencies
- **sqlglot**: SQL parser and transpiler (version 27.9.0+)

## Common Commands

### Setup and Installation
```bash
# Install Poetry if not already installed
curl -sSL https://install.python-poetry.org | python3 -

# Install project dependencies
poetry install

# Activate the virtual environment
poetry shell
```

### Development Commands
```bash
# Add a new dependency
poetry add <package-name>

# Add a development dependency
poetry add --group dev <package-name>

# Update dependencies
poetry update

# Show installed packages
poetry show

# Run Python scripts within the project environment
poetry run python <script.py>
```

## Project Structure

Currently, this is a newly initialized project with minimal structure. The main components are:
- `pyproject.toml`: Project configuration and dependencies
- `poetry.lock`: Locked dependency versions

## Implementation Notes

Since this project is focused on PostgreSQL emulation using SQLGlot, when implementing features:
1. Leverage SQLGlot's parsing and transpilation capabilities for SQL handling
2. Consider PostgreSQL-specific SQL features and syntax when designing the emulator
3. Use Poetry for all dependency management operations