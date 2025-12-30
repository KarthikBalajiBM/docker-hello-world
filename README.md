# Hello Docker

A simple Python application containerized with Docker that prints a hello message.

## What is Docker?

Docker is a platform for developing, shipping, and running applications inside containers. Containers allow you to package an application with all its dependencies into a standardized unit that can run consistently across different environments, from development to production.

In this project, Docker is used to containerize a simple Python script, ensuring it runs the same way regardless of the host system's configuration. This means you can run the Python application on any machine with Docker installed, without needing to install Python or any other dependencies on the host system.

## How It Works

The Python code is interpreted inside the Docker container using the Python runtime included in the base image (`python:3.12-slim`). The container provides an isolated environment where the script executes, separate from the host system's resources. When you run the container, Docker starts a lightweight virtual environment containing Python and the application code, allowing it to run consistently across different machines.

## Prerequisites

- Docker installed and running on your machine.

## Running the Application

### Option 1: Pull from Docker Hub

1. Pull the Docker image:
   ```
   docker pull karthikbalajitryhardtobedev/hello-docker:1.0
   ```

2. Run the container:
   ```
   docker run karthikbalajitryhardtobedev/hello-docker:1.0
   ```

### Option 2: Build Locally

If you have the source files (`Dockerfile` and `hello_world.py`):

1. Clone or download the repository.

2. Build the Docker image:
   ```
   docker build -t hello-docker .
   ```

3. Run the container:
   ```
   docker run hello-docker
   ```

## Expected Output

When you run the container, you should see:
```
Hello, Docker. I am not running on your machine.
```