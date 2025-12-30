# Docker Static Website with Nginx

This project demonstrates how to serve a static website using Docker and Docker Compose, with Nginx acting as a reverse proxy in front of an Apache web server.

## Architecture

Browser → Nginx → Apache (static files)

## Technologies Used

- Docker
- Docker Compose
- Nginx
- Apache HTTP Server

## How to Run

```bash
docker compose up --build
Then open:

http://localhost
```

## Preview

![Static Website Preview](images/preview.png)