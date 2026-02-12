# Automated Django Deployment Script (EC2 + Docker + Nginx)

Live Application:
http://3.6.41.121/

---

## Overview

This project contains a Bash deployment script used to deploy a Dockerized Django application on an AWS EC2 instance.

The script automates the full deployment process including:

- System update
- Docker installation (if not already installed)
- Nginx installation (if not already installed)
- Git repository cloning or pulling latest changes
- Docker image build
- Old container removal
- New container deployment
- Nginx reverse proxy configuration
- Basic health verification

---

## Deployment Architecture

```
Internet
   ↓
Nginx (Port 80)
   ↓
Docker Container (Port 8000)
   ↓
Gunicorn
   ↓
Django Application
```

---

## Deployment Script (deploy.sh)

```bash
#!/bin/bash

set -e

APP_NAME="script_deployment_app"
CONTAINER_NAME="django-container"
REPO_URL="https://github.com/Amitkumar-Vaghela/script_deployment_app.git"
PROJECT_DIR="/home/ubuntu/$APP_NAME"
IMAGE_NAME="$APP_NAME"

echo "Starting deployment..."

echo "Updating system..."
sudo apt update -y

echo "Installing required packages..."
sudo apt install -y docker.io nginx git

echo "Starting services..."
sudo systemctl start docker
sudo systemctl enable docker
sudo systemctl start nginx
sudo systemctl enable nginx

if [ -d "$PROJECT_DIR" ]; then
    echo "Repository exists. Pulling latest code..."
    cd "$PROJECT_DIR"
    git pull
else
    echo "Cloning repository..."
    git clone "$REPO_URL"
    cd "$PROJECT_DIR"
fi

echo "Building Docker image..."
sudo docker build -t "$IMAGE_NAME" .

if sudo docker ps -a | grep -q "$CONTAINER_NAME"; then
    echo "Removing existing container..."
    sudo docker rm -f "$CONTAINER_NAME"
fi

echo "Running new container..."
sudo docker run -d -p 8000:8000 --name "$CONTAINER_NAME" "$IMAGE_NAME"

echo "Configuring Nginx reverse proxy..."

sudo tee /etc/nginx/sites-available/default > /dev/null <<EOF
server {
    listen 80 default_server;
    listen [::]:80 default_server;

    server_name _;

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host \$host;
        proxy_set_header X-Real-IP \$remote_addr;
        proxy_set_header X-Forwarded-For \$proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto \$scheme;
    }
}
EOF

sudo systemctl restart nginx

echo "Deployment completed successfully."
echo "Application should be live at: http://3.6.41.121/"
```

---

## How to Deploy

1. SSH into your EC2 instance:

```
ssh -i key.pem ubuntu@3.6.41.121
```

2. Make the script executable:

```
chmod +x deploy.sh
```

3. Run the deployment script:

```
./deploy.sh
```

4. Open in browser:

```
http://3.6.41.121/
```

---

## Debug Commands

Check running containers:

```
docker ps
```

Check container logs:

```
docker logs django-container
```

Check Nginx status:

```
sudo systemctl status nginx
```

Test from inside server:

```
curl http://127.0.0.1:8000
```

---

## AWS Security Group Requirements

Inbound rules required:

| Type       | Port |
|------------|------|
| HTTP       | 80   |
| Custom TCP | 8000 |

Source: 0.0.0.0/0

---

## Author

Amit Kumar Vaghela  
Backend and DevOps Engineer
