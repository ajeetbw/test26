# Task Management and Data Pipeline System
A comprehensive task management system and data pipeline for managing tasks, processing sales data, and providing a RESTful API for user management.

## Project Description
This project combines a task management system, a data pipeline for processing sales data, and a RESTful API server for user management. The task management system is designed to manage tasks with different priorities and statuses, while the data pipeline generates and processes mock sales data. The RESTful API server provides endpoints for user management, including creating, reading, and updating user data.

## Tech Stack
The project utilizes the following technologies:
* **Programming Languages:** Java, Python, C, C++, JavaScript
* **Frameworks and Libraries:** None
* **Databases:** In-memory database (for demonstration purposes)

## Directory Structure
```markdown
.
├── TaskManagementSystem.java
├── StringProcessor.cpp
├── data_pipeline.py
├── file_io.c
├── main.c
├── item.h
├── server.js
├── .gitignore
├── inventory.h
├── file_io.h
├── Makefile
├── utils.c
├── utils.h
├── item.c
└── inventory.c
```

## Installation and Startup
To install and start the project, follow these steps:
1. Clone the repository using `git clone`.
2. Navigate to the project directory using `cd`.
3. Compile the C and C++ files using `make` (assuming a Makefile is present).
4. Run the Java task management system using `java TaskManagementSystem`.
5. Run the Python data pipeline using `python data_pipeline.py`.
6. Start the Node.js server using `node server.js`.

## Usage and API Examples
### Task Management System
The task management system provides a simple command-line interface for managing tasks. Tasks can be created, updated, and deleted using the following methods:
* Create a new task: `Task task = new Task(1, "Task Title", "Task Description", TaskPriority.HIGH);`
* Update a task's status: `task.setStatus(TaskStatus.IN_PROGRESS);`

### Data Pipeline
The data pipeline generates and processes mock sales data. The pipeline can be run using the `DataPipeline` class:
* Create a new data pipeline: `DataPipeline pipeline = new DataPipeline(1000);`
* Generate mock sales data: `pipeline.generate_data();`
* Process the sales data: `pipeline.process_data();`

### RESTful API Server
The RESTful API server provides endpoints for user management. The following endpoints are available:
* GET `/users`: Retrieves a list of all users.
* GET `/users/:id`: Retrieves a user by ID.
* POST `/users`: Creates a new user.
* Example usage: `curl -X GET http://localhost:3000/users`

## Contributing
Contributions are welcome. To contribute, please fork the repository and submit a pull request with your changes.

## Licensing
This project is licensed under the MIT License. See the LICENSE file for details.