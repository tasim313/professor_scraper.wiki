📂 Project Structure
Before starting, our project will follow this directory structure:

professor_scraper/
│── backend/           # Django REST API (from GitHub)
│── frontend/          # Next.js app (to be created)
│── nginx/             # Nginx configuration
│   ├── nginx.conf
│── docker-compose.yml
│── .env

1️⃣ Clone Django Project from GitHub
First, clone our Django REST API repository into the backend/ directory

mkdir my-app && cd my-app
git clone git@github.com:tasim313/professor_scraper.git backend

Create a Dockerfile for Django
Inside backend/, create a Dockerfile:
cd backend
touch Dockerfile

backend/Dockerfile:
# Use official Python image
FROM python:3.10

# Set the working directory in the container
WORKDIR /app

# Copy the requirements file and install dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy the Django project
COPY . .

# Expose the port for Django
EXPOSE 8000

# Run migrations and start Gunicorn
CMD ["sh", "-c", "python manage.py migrate && gunicorn professor_scraper.wsgi:application --bind 0.0.0.0:8000"]



3️⃣ Set Up PostgreSQL, Redis, Celery, and Next.js in docker-compose.yml
Create a docker-compose.yml file in the root of my-app/:
touch docker-compose.yml
inside docker-compose.yml:
version: '3.8'

services:
  nginx:
    image: nginx:latest
    container_name: nginx-proxy
    depends_on:
      - backend
      - frontend
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro
    ports:
      - "80:80"
    networks:
      - my_network
    restart: always

  db:
    image: postgres:15
    container_name: postgres-db
    restart: always
    env_file:
      - .env
    volumes:
      - postgres_data:/var/lib/postgresql/data
    networks:
      - my_network

  redis:
    image: redis:alpine
    container_name: redis-cache
    restart: always
    ports:
      - "6379:6379"
    networks:
      - my_network

  backend:
    build: ./backend
    container_name: django-backend
    depends_on:
      - db
      - redis
    env_file:
      - .env
    volumes:
      - ./backend:/app
    ports:
      - "8000:8000"
    networks:
      - my_network
    restart: always

  frontend:
    build: ./frontend
    container_name: nextjs-frontend
    depends_on:
      - backend
    volumes:
      - ./frontend:/app
    ports:
      - "3000:3000"
    networks:
      - my_network
    restart: always

  celery:
    build: ./backend
    container_name: celery-worker
    command: celery -A professor_scraper worker --loglevel=info
    depends_on:
      - backend
      - redis
    env_file:
      - .env
    networks:
      - my_network
    restart: always

  celery-beat:
    build: ./backend
    container_name: celery-beat
    command: celery -A professor_scraper beat --loglevel=info
    depends_on:
      - backend
      - redis
    env_file:
      - .env
    networks:
      - my_network
    restart: always

networks:
  my_network:
    driver: bridge

volumes:
  postgres_data:


4️⃣ Create nginx.conf for Reverse Proxy
Create the nginx/ directory and the nginx.conf file:
mkdir nginx
touch nginx/nginx.conf
nginx/nginx.conf:
events {}

http {
    upstream backend {
        server backend:8000;
    }

    upstream frontend {
        server frontend:3000;
    }

    server {
        listen 80;

        location /api/ {
            proxy_pass http://backend;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }

        location / {
            proxy_pass http://frontend;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }
    }
}

Create .env File
Create a .env file in the root of my-app/:
touch .env

6️⃣ Create a Next.js Frontend (Optional)
don’t have a frontend yet, create one:

npx create-next-app frontend

inside frontend/, create a Dockerfile
touch frontend/Dockerfile

FROM node:18

WORKDIR /app

COPY package.json package-lock.json ./
RUN npm install

COPY . .

RUN npm run build

EXPOSE 3000

CMD ["npm", "run", "start"]


7️⃣ Run Everything
 go back to the root of my-app/ and run:
docker-compose up --build -d
