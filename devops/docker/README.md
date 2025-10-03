# Docker + Python Flask Boilerplate

This template provides a minimal setup for running a Python Flask web application inside a Docker container.

## What is Docker?
Docker is a platform that enables developers to package applications into containers—standardized executable components combining application source code with the operating system (OS) libraries and dependencies required to run that code in any environment.

## Files in this Template
* `app.py`: A very simple "Hello, World" web server using the Flask framework.
* `requirements.txt`: A list of the Python dependencies required for the app (just Flask).
* `Dockerfile`: The instruction manual for Docker to build an image containing the Flask application.

## How to Use

1.  **Build the Docker image:**
    From this directory, run the `docker build` command.
    ```bash
    docker build -t my-flask-app .
    ```

2.  **Run the Docker container:**
    This command runs the image you just built and maps port 8080 on your machine to port 80 in the container.
    ```bash
    docker run -p 8080:80 my-flask-app
    ```

3.  **Verify:**
    Open your web browser and navigate to [http://localhost:8080](http://localhost:8080). You should see the message "Hello, from Docker!".