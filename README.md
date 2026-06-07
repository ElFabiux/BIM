# BIM

Desktop Building Information Modeling application designed to manage construction projects, user roles, project assignments, and basic architectural/structural design workflows through a JavaFX client and a Python backend.

## Overview

BIM is a desktop-based management and design tool created to support the construction project lifecycle. The application provides different workspaces for administrators, engineers, and designers, allowing each role to interact with the system according to its responsibilities.

The project combines a JavaFX desktop interface with a Python backend server and a MariaDB database. The Java client handles the user interface, CAD-like workspace, role-based navigation, and local interaction, while the backend manages data persistence and request processing.

## Key Features

* Desktop application built with JavaFX
* Role-based authentication and navigation
* Administrator dashboard for user and project management
* Engineer workspace for project creation, assignments, progress review, and reports
* Designer CAD workspace for creating architectural and structural plans
* Grid-based canvas for placing construction objects
* Drag-and-drop style object manipulation
* Separate architectural and structural design views
* Project loading and saving through backend synchronization
* MariaDB database persistence
* Python backend server with SQLAlchemy ORM
* Asynchronous client-server communication
* Custom serialization format for transmitting project and object data
* FXML-based interface with CSS styling

## Tech Stack

* Java
* JavaFX
* Maven
* FXML
* CSS
* Python
* MariaDB
* SQLAlchemy
* HTTP
* JDBC

## Architecture

The system follows a two-tier architecture:

### JavaFX Client

The client is a desktop application built with JavaFX. It manages the graphical interface, scene navigation, role-specific modules, user interactions, and the CAD workspace.

The client follows an MVC-inspired structure:

* **Views:** Defined with FXML files
* **Controllers:** Handle events, UI logic, and backend communication
* **Models:** Represent entities such as users, projects, construction papers, and construction objects

### Python Backend

The backend is a Python server that receives requests from the JavaFX client, routes actions to the correct data module, interacts with the MariaDB database, and returns responses to the client.

The backend uses SQLAlchemy to manage database access and object-relational mapping.

### Database Layer

The database stores users, projects, construction papers, construction objects, materials, and relationships between objects and materials.

MariaDB is used as the relational database, supporting the application's multi-user and project-based workflows.

## User Roles

### Administrator

The administrator manages system users and projects. This role can create, update, search, and deactivate users, as well as manage project records and role assignments.

### Engineer

The engineer manages the project lifecycle. This includes creating projects, assigning designers, reviewing project progress, viewing architectural and structural plans, checking materials, and generating project reports.

### Designer

The designer works in the CAD workspace. This role can place and manipulate construction objects on a grid-based canvas, switch between architectural and structural views, and save project progress.

## CAD Workspace

The designer module provides a CAD-like workspace where users can create project plans using visual construction objects.

The workspace includes:

* A central drawing canvas
* A sidebar with construction object templates
* Architectural view for doors, walls, and windows
* Structural view for columns and crown beams
* Grid background for alignment
* Object position tracking
* Project persistence through backend synchronization

## Data Flow

The application starts at the login screen. After authentication, the system loads the correct module depending on the user role.

General flow:

1. The user logs in through the JavaFX client.
2. The client sends the credentials to the Python backend.
3. The backend validates the user against the MariaDB database.
4. The application redirects the user to the correct role-based module.
5. User actions are sent to the backend through asynchronous requests.
6. The backend processes the request and updates the database.
7. The client receives the response and updates the interface.

## Getting Started

### Requirements

* Java 11
* Maven
* JavaFX
* Python
* MariaDB
* SQLAlchemy
* MariaDB connector

### Run the JavaFX Client

Install dependencies and run the client with Maven:

```bash
mvn clean javafx:run
```

### Run the Python Backend

Navigate to the backend folder and run the server entry point:

```bash
python main.py
```

Before running the project, configure the backend host, port, database connection, and local environment according to your machine.

## Project Purpose

This project was created to practice desktop application development, role-based systems, client-server communication, database persistence, and CAD-style interaction inside a construction management context.

It demonstrates experience with JavaFX, Python backend development, relational databases, asynchronous communication, MVC-style organization, project management workflows, and interactive graphical interfaces.
