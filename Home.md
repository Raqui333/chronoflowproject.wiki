# ChronoFlowProject Wiki

Welcome to the **ChronoFlowProject** documentation! This Wiki will guide you through understanding, setting up, and contributing to the project.

---

## Table of Contents

1. [About the Project](#about-the-project)  
2. [Getting Started](#getting-started)  
   - [Prerequisites](#prerequisites)  
   - [Installation](#installation)  
   - [Running the Project](#running-the-project)  
3. [Features](#features)  
4. [Contributing](#contributing)  
5. [Troubleshooting](#troubleshooting)  
6. [License](#license)

---

## About the Project

**ChronoFlowProject** is a **task management system** designed to streamline workflows, track tasks, and enhance productivity. With features like hierarchical task organization, user assignments, and progress tracking, ChronoFlowProject will provides a robust solution for teams and individuals.

## Getting Started

### Prerequisites

Before setting up the project, ensure you have the following tools installed on your system:

Ensure the following tools are installed on your system:
- [Docker](https://www.docker.com/)
- [Docker Compose](https://docs.docker.com/compose/)

---

### Steps to Run the Project

1. Clone this repository:
   ```bash
   git clone https://github.com/Raqui333/chronoflowproject.git
   cd chronoflowproject
   ```

2. Set Up Environment Variables: Create a .env file based on .env.example. Either in the root folder and backend folder:
   ```/.env
   POSTGRES_USER="postgres_user"
   POSTGRES_PASSWORD="postgres_password"
   POSTGRES_DB="database_name"
   ```

   ```/backend/.env
   DATABASE_URL="postgresql://<postgres_user>:<postges_password>@localhost:5432/database_name"
   ```

3. Build and run the containers using Docker Compose, first the database container:
   ```bash
   docker-compose up -d database
   ```

4. Generate the database struct, either with Prisma or SQL.
   1. With Prisma (recommended)
   ```bash
   cd backend
   npx