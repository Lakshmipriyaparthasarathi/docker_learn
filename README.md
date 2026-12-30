# XO Game – Dockerized Web Application

## Project Overview
This project is a simple Tic-Tac-Toe (XO) game developed using Python and Flask. It allows two players to play the game through a web browser.

The application is containerized using Docker and deployed on Render, making it accessible online.

## Live Demo
Play the game here:

**https://docker-file-q365.onrender.com**

## Technologies Used
- Python 3.9
- Flask
- HTML, CSS and JavaScript
- Docker
- Gunicorn
- Render (Deployment)

## Project Structure
```text
xoxo_game/
│
├── app.py
├── requirements.txt
├── Dockerfile
└── README.md
```

## Docker Implementation
1. Created a Dockerfile using the Python 3.9 slim image.
2. Set the working directory inside the container.
3. Installed the required Python packages.
4. Copied the application files into the container.
5. Configured Gunicorn to run the Flask application.

## Run the Project Locally

Clone the repository:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd xoxo_game
```

Install dependencies:

```bash
py -3.10 -m pip install -r requirements.txt
```

Run the application:

```bash
py -3.10 app.py
```

Open `http://localhost:8000` or the local URL shown in the terminal.

## Run Using Docker

Build the Docker image:

```bash
docker build -t xoxo-game .
```

Run the Docker container:

```bash
docker run -p 8000:8000 xoxo-game
```

Open `http://localhost:8000` in your browser.

## Deployment
The application was successfully containerized using Docker and deployed on Render.

## Author
Lakshmi Priya P.
