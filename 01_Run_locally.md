# Hyperswitch Local Development Setup Guide

Complete installation and setup guide for running Hyperswitch locally on Windows, macOS, and Linux.

## Table of Contents

1. [Prerequisites Installation](#prerequisites-installation)
2. [Database Setup](#database-setup)
3. [Hyperswitch Installation](#hyperswitch-installation)
4. [Configuration](#configuration)
5. [Running the Application](#running-the-application)
6. [Troubleshooting](#troubleshooting)
7. [Common Issues and Solutions](#common-issues-and-solutions)

## Prerequisites Installation

### 1. Rust & Cargo

#### Windows
```powershell
# Download and run rustup-init.exe from https://rustup.rs/
# Or using Chocolatey
choco install rust

# Verify installation
rustc --version
cargo --version
```

#### macOS
```bash
# Using Homebrew (recommended)
brew install rust

# Or using curl
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source $HOME/.cargo/env

# Verify installation
rustc --version
cargo --version
```

#### Linux (Ubuntu/Debian)
```bash
# Update package manager
sudo apt update

# Install Rust
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source $HOME/.cargo/env

# Install build essentials
sudo apt install build-essential

# Verify installation
rustc --version
cargo --version
```

#### Linux (CentOS/RHEL/Fedora)
```bash
# Install Rust
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source $HOME/.cargo/env

# Install development tools
sudo dnf groupinstall "Development Tools"
# OR for older versions
sudo yum groupinstall "Development Tools"

# Verify installation
rustc --version
cargo --version
```

### 2. Rust Nightly Toolchain
```bash
# Install nightly toolchain
rustup toolchain install nightly
rustup default nightly

# Verify
rustup show
```

### 3. cargo-generate
```bash
cargo install cargo-generate
```

### 4. PostgreSQL

#### Windows
```powershell
# Using Chocolatey
choco install postgresql

# Using Scoop
scoop install postgresql

# Or download installer from https://www.postgresql.org/download/windows/
```

#### macOS
```bash
# Using Homebrew (recommended)
brew install postgresql
brew services start postgresql

# Using MacPorts
sudo port install postgresql15-server
sudo port load postgresql15-server
```

#### Linux (Ubuntu/Debian)
```bash
# Install PostgreSQL
sudo apt update
sudo apt install postgresql postgresql-contrib

# Start PostgreSQL service
sudo systemctl start postgresql
sudo systemctl enable postgresql
```

#### Linux (CentOS/RHEL/Fedora)
```bash
# Install PostgreSQL
sudo dnf install postgresql-server postgresql-contrib
# OR for older versions
sudo yum install postgresql-server postgresql-contrib

# Initialize database
sudo postgresql-setup --initdb

# Start and enable service
sudo systemctl start postgresql
sudo systemctl enable postgresql
```

### 5. Redis

#### Windows
```powershell
# Using Chocolatey
choco install redis-64

# Or download from https://github.com/tporadowski/redis/releases
```

#### macOS
```bash
# Using Homebrew
brew install redis
brew services start redis
```

#### Linux (Ubuntu/Debian)
```bash
sudo apt update
sudo apt install redis-server

# Start Redis service
sudo systemctl start redis-server
sudo systemctl enable redis-server
```

#### Linux (CentOS/RHEL/Fedora)
```bash
sudo dnf install redis
# OR
sudo yum install redis

# Start and enable Redis
sudo systemctl start redis
sudo systemctl enable redis
```

### 6. diesel_cli
```bash
# Install diesel CLI with PostgreSQL support
cargo install diesel_cli --no-default-features --features postgres
```

### 7. Just Command Runner
```bash
# Install just
cargo install just

# Verify installation
just --version
```

### 8. Protobuf

#### Windows
```powershell
# Using Chocolatey
choco install protoc

# Using Scoop
scoop install protobuf
```

#### macOS
```bash
# Using Homebrew
brew install protobuf
```

#### Linux (Ubuntu/Debian)
```bash
sudo apt update
sudo apt install protobuf-compiler libprotobuf-dev
```

#### Linux (CentOS/RHEL/Fedora)
```bash
sudo dnf install protobuf-compiler protobuf-devel
# OR
sudo yum install protobuf-compiler protobuf-devel
```

## Database Setup

### 1. Ensure PostgreSQL is Running

#### Check if PostgreSQL is running
```bash
# Test connection
pg_isready -h localhost -p 5432
```

#### Start PostgreSQL if not running

**Windows:**
```powershell
# Start PostgreSQL service
net start postgresql-x64-15
# OR
sc start postgresql-x64-15
```

**macOS:**
```bash
# Using Homebrew
brew services start postgresql

# Using pg_ctl
pg_ctl -D /usr/local/var/postgres start
```

**Linux:**
```bash
# Start PostgreSQL service
sudo systemctl start postgresql

# Check status
sudo systemctl status postgresql
```

### 2. Create Database User and Database

#### Connect to PostgreSQL
```bash
# Connect as superuser (usually postgres)
sudo -u postgres psql
# OR on some systems
psql -U postgres
```

#### Create Role and Database

> **Note:** Ensure that the credentials you use match those provided in this guide.


```sql
-- Create the user
CREATE ROLE db_user WITH LOGIN PASSWORD 'db_pass';

-- Create the database
CREATE DATABASE hyperswitch_db;

-- Grant privileges
GRANT ALL PRIVILEGES ON DATABASE hyperswitch_db TO db_user;

-- Connect to the database
\c hyperswitch_db

-- Grant schema privileges
GRANT ALL ON SCHEMA public TO db_user;

-- Exit
\q
```

#### Verify Database Connection
```bash
# Test connection with new credentials
psql -h localhost -p 5432 -U db_user -d hyperswitch_db
```

Enter `db_pass` when prompted. You should see `hyperswitch_db=>` prompt.

## Hyperswitch Installation

### 1. Clone Repository
```bash
# Using SSH (recommended if you have SSH keys set up)
git clone git@github.com:juspay/hyperswitch.git

# OR using HTTPS
git clone https://github.com/juspay/hyperswitch.git

# Navigate to directory
cd hyperswitch
```

### 2. Build the Project
```bash
# Build in development mode
cargo build

# OR build in release mode (takes longer but more optimized)
cargo build --release
```


### 2. Run Hyperswitch

#### Using Cargo
```bash
# Run in development mode
cargo run

# OR run with release build
cargo run --release
```



### 3. Verify Installation

Once the application starts, you should see logs indicating the server is running. Test the API:

```bash
# Test health endpoint
curl -X GET http://localhost:8080/health


# expected reply: 

# health is good%  

```

You can also check which servers are ready. Test the api: 

```bash
# Test health endpoint
curl -X GET http://localhost:8080/health/ready 

# expected reply:

# {"database":true,"redis":true,"analytics":true,"opensearch":false,"outgoing_request":true,"unified_connector_service":null}%
```

## Verification Checklist

Before running Hyperswitch, ensure:

- [ ] Rust nightly toolchain is installed and set as default
- [ ] PostgreSQL is running and accessible
- [ ] Redis is running and accessible
- [ ] Database user `db_user` exists with password `db_pass`
- [ ] Database `hyperswitch_db` exists with proper permissions
- [ ] All cargo dependencies are installed (`cargo-generate`, `diesel_cli`, `just`)
- [ ] Protobuf compiler is installed
- [ ] Database migrations have been applied successfully
- [ ] Environment variables or configuration files are set up correctly
- [ ] All required ports (5432 for PostgreSQL, 6379 for Redis, 8080 for Hyperswitch) are available

## Next Steps

After successful installation:

1. Explore the API documentation
2. Set up additional configuration for your use case
3. Configure payment processors
4. Set up monitoring and logging
5. Consider containerization for easier deployment

For more detailed information, refer to the official Hyperswitch documentation and community resources.