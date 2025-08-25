# Hyperswitch Docker Setup Guide

Quick and easy setup guide for running Hyperswitch using Docker Compose.

## Table of Contents

1. [System Requirements](#system-requirements)
2. [Prerequisites](#prerequisites)
3. [Installation](#installation)
4. [Running the Application](#running-the-application)
5. [Verification](#verification)
6. [Management Commands](#management-commands)

## System Requirements

### Hardware Requirements
- **RAM**: Minimum 15 GB of free memory
- **Disk Space**: Minimum 30 GB allocated to Docker
- **CPU**: 4+ cores recommended

### Software Requirements
- Docker Engine 20.10.0 or later
- Docker Compose V2

## Prerequisites

### Docker Installation

#### Windows
```powershell
# Download and install Docker Desktop from:
# https://www.docker.com/products/docker-desktop/

# Verify installation
docker --version
docker compose version
```

#### macOS
```bash
# Using Homebrew
brew install --cask docker

# Or download Docker Desktop from:
# https://www.docker.com/products/docker-desktop/

# Verify installation
docker --version
docker compose version
```

#### Linux (Ubuntu/Debian)
```bash
# Update package index
sudo apt update

# Install prerequisites
sudo apt install apt-transport-https ca-certificates curl gnupg lsb-release

# Add Docker's official GPG key
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg

# Add Docker repository
echo "deb [arch=amd64 signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Install Docker Engine
sudo apt update
sudo apt install docker-ce docker-ce-cli containerd.io docker-compose-plugin

# Start Docker service
sudo systemctl start docker
sudo systemctl enable docker

# Add user to docker group
sudo usermod -aG docker $USER

# Verify installation
docker --version
docker compose version
```

#### Linux (CentOS/RHEL/Fedora)
```bash
# Install Docker
sudo dnf install docker docker-compose-plugin
# OR for older versions
sudo yum install docker docker-compose-plugin

# Start Docker service
sudo systemctl start docker
sudo systemctl enable docker

# Add user to docker group
sudo usermod -aG docker $USER

# Verify installation
docker --version
docker compose version
```

### Configure Docker Resources

#### Docker Desktop (Windows/macOS)
1. Open Docker Desktop
2. Go to Settings → Resources
3. Allocate at least:
   - **Memory**: 15 GB
   - **Disk**: 30 GB
4. Click "Apply & Restart"

#### Linux
```bash
# Check available disk space
df -h

# Check available memory
free -h

# Ensure Docker has enough space allocated
sudo systemctl restart docker
```

## Installation

### 1. Clone Repository

```bash
# Using SSH (recommended if you have SSH keys set up)
git clone git@github.com:juspay/hyperswitch.git

# OR using HTTPS
git clone https://github.com/juspay/hyperswitch.git

# Navigate to directory
cd hyperswitch
```

### 2. Verify Docker Compose Files

Check that the required Docker Compose files exist:
```bash
# List Docker Compose files
ls -la docker-compose*.yml

# You should see:
# docker-compose.yml
# docker-compose-development.yml
```

## Running the Application

### Production Mode
```bash
# Start all services in detached mode
docker compose up -d
```

### Development Mode
```bash
# Start development services in detached mode
docker compose -f docker-compose-development.yml up -d
```

### View Startup Logs
```bash
# View logs for all services
docker compose logs

# View logs for specific service
docker compose logs hyperswitch-server

# Follow logs in real-time
docker compose logs -f
```

### Check Running Containers
```bash
# List running containers
docker compose ps

# View container resource usage
docker stats
```

## Verification

### Health Check Endpoints

Once the application starts, verify that all services are running:

```bash
# Test main health endpoint
curl http://localhost:8080/health

# Test readiness endpoint
curl http://localhost:8080/health/ready

# Expected response format for health:
# health is good

# Expected response format for ready:
# {
#   "database": true,
#   "redis": true,
#   "analytics": true,
#   "opensearch": false,
#   "outgoing_request": true,
#   "unified_connector_service": null
# }
```


### API Endpoint Testing

```bash
# Test various endpoints
curl -X GET http://localhost:8080/health
curl -X GET http://localhost:8080/health/ready
```

## Management Commands

### Start Services
```bash
# Start all services
docker compose up -d

# Start specific service
docker compose up -d hyperswitch-server
```

### Stop Services
```bash
# Stop all services
docker compose down

# Stop and remove volumes (caution: removes data)
docker compose down -v

# Stop specific service
docker compose stop hyperswitch-server
```

### Restart Services
```bash
# Restart all services
docker compose restart

# Restart specific service
docker compose restart hyperswitch-server
```

### View Logs
```bash
# View all logs
docker compose logs

# View logs for specific service
docker compose logs hyperswitch-server
docker compose logs postgres
docker compose logs redis

# Follow logs in real-time
docker compose logs -f hyperswitch-server
```


### Cleanup Operations
```bash
# Remove stopped containers
docker compose rm

# Remove unused images and volumes
docker system prune -a

# Remove specific service containers
docker compose rm hyperswitch-server
```

### Monitor Resources
```bash
# View resource usage
docker stats

# View disk usage
docker system df

# View container processes
docker compose top
```



## Next Steps

After successful setup:

1. Configure payment connectors
2. Set up webhooks
3. Integrate with your application
4. Configure monitoring and alerting
5. Set up backup procedures

For more detailed configuration and API documentation, refer to the official Hyperswitch documentation.