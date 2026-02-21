# DevOps Engineer Interview Preparation - InfinitiBit

## 12 Essential Questions & Answers

---

### 1. CI/CD Pipeline Design & Implementation

**Question:** Walk me through how you would design a CI/CD pipeline for a microservices application. What stages would you include and why?

**Answer:**
For a microservices application, I would design a multi-stage pipeline with the following stages:

1. **Source Stage**: Triggered by Git webhook (GitHub Actions) on push/PR
2. **Build Stage**: 
   - Compile code and run unit tests
   - Build Docker images with semantic versioning tags
   - Scan for vulnerabilities using tools like Trivy or Snyk
3. **Test Stage**:
   - Run integration tests
   - Perform static code analysis (SonarQube)
   - Security scanning (SAST/DAST)
4. **Artifact Stage**:
   - Push Docker images to container registry (ECR/GCR/ACR)
   - Tag with commit SHA and semantic version
5. **Deploy to Staging**:
   - Deploy using Terraform/Helm
   - Run smoke tests and health checks
6. **Approval Gate**: Manual approval for production
7. **Deploy to Production**:
   - Blue-green or canary deployment strategy
   - Monitor metrics and rollback if needed

Key principles I follow:
- Fail fast: catch issues early in the pipeline
- Immutable artifacts: same image from dev to prod
- Automated testing at every stage
- Clear rollback strategy

---

### 2. Dockerfile Optimization & Best Practices

**Question:** Review this Dockerfile and explain what's wrong with it. How would you fix it?

```dockerfile
FROM ubuntu:latest
RUN apt-get update
RUN apt-get install -y python3
RUN apt-get install -y python3-pip
COPY . /app
RUN pip3 install -r /app/requirements.txt
CMD python3 /app/app.py
```

**Answer:**
**Issues identified:**

1. **Using `latest` tag**: Not reproducible, can break builds
2. **Multiple RUN layers**: Creates unnecessary image layers
3. **No cleanup**: apt cache not removed
4. **Running as root**: Security risk
5. **No WORKDIR**: Poor organization
6. **Missing .dockerignore**: Copies unnecessary files
7. **Heavy base image**: Ubuntu is overkill for Python apps

**Optimized Dockerfile:**

```dockerfile
# Use specific, minimal base image
FROM python:3.11-slim

# Set working directory
WORKDIR /app

# Create non-root user
RUN useradd -m -u 1000 appuser && \
    chown -R appuser:appuser /app

# Copy requirements first (layer caching)
COPY --chown=appuser:appuser requirements.txt .

# Install dependencies in one layer and cleanup
RUN pip3 install --no-cache-dir -r requirements.txt

# Copy application code
COPY --chown=appuser:appuser . .

# Switch to non-root user
USER appuser

# Use EXPOSE for documentation
EXPOSE 8000

# Use exec form of CMD
CMD ["python3", "app.py"]
```

**Key improvements:**
- Reduced image size by 60-70%
- Better security with non-root user
- Optimized layer caching
- Reproducible builds with specific version

---

### 3. Kubernetes Deployment Troubleshooting

**Question:** A pod is in CrashLoopBackOff state. Walk me through your debugging process.

**Answer:**
My systematic approach:

**Step 1: Check pod status and events**
```bash
kubectl get pods
kubectl describe pod <pod-name>
```
Look for: Recent events, restart count, exit codes

**Step 2: Check logs**
```bash
kubectl logs <pod-name>
kubectl logs <pod-name> --previous  # Previous crashed container
```

**Step 3: Common causes and solutions**

| Cause | Symptoms | Solution |
|-------|----------|----------|
| Application error | Exit code 1, error in logs | Fix application code |
| Missing ConfigMap/Secret | MountVolume.SetUp failed | Verify resources exist |
| Resource limits | OOMKilled (exit 137) | Increase memory limits |
| Liveness probe failing | Unhealthy status | Adjust probe settings |
| Image pull error | ErrImagePull | Check registry access |
| Wrong command/args | Quick exits | Verify ENTRYPOINT/CMD |

**Step 4: Interactive debugging**
```bash
# Check if image works
kubectl run test --image=<image> --rm -it -- /bin/sh

# Check resource constraints
kubectl top pod <pod-name>
kubectl describe node <node-name>
```

**Step 5: Review configuration**
```bash
kubectl get deployment <name> -o yaml
```
Check: resource requests/limits, environment variables, volume mounts, probes

**Real example from my experience:**
A pod was crashing due to a liveness probe checking `/health` endpoint before the app finished initialization (30 seconds). Solution: Added `initialDelaySeconds: 45` to the probe.

---

### 4. Terraform State Management & Best Practices

**Question:** Explain Terraform state management. What happens if two engineers run `terraform apply` simultaneously? How do you prevent issues?

**Answer:**

**Understanding Terraform State:**
- State file tracks real infrastructure and maps to configuration
- Contains resource metadata, dependencies, and outputs
- Critical for Terraform to know what exists and what to change

**Concurrent Execution Problem:**
If two engineers run `terraform apply` simultaneously:
1. Both read the same state file
2. Both plan different changes
3. Both try to apply, causing conflicts
4. State file gets corrupted
5. Resources might be created/destroyed unexpectedly

**Prevention Strategies:**

**1. Remote State with Locking (Recommended)**
```hcl
terraform {
  backend "s3" {
    bucket         = "company-terraform-state"
    key            = "prod/infrastructure.tfstate"
    region         = "us-east-1"
    encrypt        = true
    dynamodb_table = "terraform-state-lock"  # Provides locking
  }
}
```

**2. State Locking Workflow:**
- Engineer A runs `terraform apply`
- DynamoDB lock acquired
- Engineer B tries to apply → blocked with lock message
- Engineer A completes → lock released
- Engineer B can proceed

**3. Additional Best Practices:**
```hcl
# Use workspaces for environments
terraform workspace new production
terraform workspace new staging

# Enable versioning on S3 bucket
resource "aws_s3_bucket_versioning" "state" {
  bucket = aws_s3_bucket.terraform_state.id
  versioning_configuration {
    status = "Enabled"
  }
}

# Use separate state files per environment
# staging/terraform.tfstate
# production/terraform.tfstate
```

**4. CI/CD Integration:**
- Run Terraform only in CI/CD pipelines
- Use branch protection and PR reviews
- Implement approval workflow for production
- Use `terraform plan` in PR checks

**5. Team Workflow:**
```bash
# Always plan first
terraform plan -out=tfplan

# Review plan before applying
terraform show tfplan

# Apply with auto-approve only in CI/CD
terraform apply tfplan
```

---

### 5. Linux Troubleshooting - High CPU Usage

**Question:** A production server has 100% CPU usage. Walk me through your investigation and resolution process.

**Answer:**

**Step 1: Identify the problem process**
```bash
# Real-time monitoring
top -c
# Or use htop for better visualization
htop

# Sorted by CPU usage
ps aux --sort=-%cpu | head -10

# Check load average
uptime
# Load average > CPU cores = problem
```

**Step 2: Investigate the process**
```bash
# Find process details
ps -ef | grep <PID>

# Check process threads
top -H -p <PID>

# View open files
lsof -p <PID>

# Check system calls (if needed)
strace -p <PID>
```

**Step 3: Common scenarios and solutions**

**Scenario A: Runaway application process**
```bash
# Check logs
journalctl -u <service-name> -n 100 --no-pager

# Restart service gracefully
systemctl restart <service-name>

# If unresponsive, force kill
kill -9 <PID>
```

**Scenario B: Too many processes**
```bash
# Count processes by name
ps aux | grep <process> | wc -l

# Find resource-hungry containers (if Docker)
docker stats
docker top <container-id>
```

**Scenario C: Zombie processes**
```bash
# Find zombies
ps aux | grep 'Z'

# Kill parent process
kill <parent-PID>
```

**Step 4: System-level checks**
```bash
# Check for I/O wait
iostat -x 2 5
# High %iowait = disk bottleneck

# Memory pressure causing swap
free -h
vmstat 2 5

# Network issues
netstat -antp | grep ESTABLISHED | wc -l
```

**Step 5: Prevention & monitoring**
```bash
# Set up monitoring alerts
# Prometheus + Grafana or CloudWatch

# Configure resource limits (systemd)
# /etc/systemd/system/myapp.service
[Service]
CPUQuota=80%
MemoryLimit=2G

# For containers
docker run --cpus=".5" --memory="512m" myapp

# In Kubernetes
resources:
  limits:
    cpu: "1"
    memory: "1Gi"
  requests:
    cpu: "500m"
    memory: "512Mi"
```

**Real example:**
Nginx was at 100% CPU due to a regex DOS attack in location block. Solution: Implemented rate limiting and fixed regex pattern.

```nginx
location /api {
    limit_req zone=api_limit burst=10;
    # Fixed regex to be non-backtracking
}
```

---

### 6. GitHub Actions Pipeline Implementation

**Question:** Create a GitHub Actions workflow for a Node.js application that builds, tests, and deploys to AWS ECS.

**Answer:**

```yaml
name: CI/CD Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

env:
  AWS_REGION: us-east-1
  ECR_REPOSITORY: my-nodejs-app
  ECS_CLUSTER: production-cluster
  ECS_SERVICE: nodejs-service
  CONTAINER_NAME: nodejs-app

jobs:
  test:
    name: Test
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v3

      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Run linting
        run: npm run lint

      - name: Run unit tests
        run: npm test

      - name: Run security audit
        run: npm audit --audit-level=moderate

  build-and-push:
    name: Build and Push Docker Image
    needs: test
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    outputs:
      image: ${{ steps.build-image.outputs.image }}
    
    steps:
      - name: Checkout code
        uses: actions/checkout@v3

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v2
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ${{ env.AWS_REGION }}

      - name: Login to Amazon ECR
        id: login-ecr
        uses: aws-actions/amazon-ecr-login@v1

      - name: Build, tag, and push image
        id: build-image
        env:
          ECR_REGISTRY: ${{ steps.login-ecr.outputs.registry }}
          IMAGE_TAG: ${{ github.sha }}
        run: |
          docker build -t $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG .
          docker tag $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG $ECR_REGISTRY/$ECR_REPOSITORY:latest
          docker push $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG
          docker push $ECR_REGISTRY/$ECR_REPOSITORY:latest
          echo "image=$ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG" >> $GITHUB_OUTPUT

      - name: Scan image for vulnerabilities
        run: |
          docker run --rm \
            -v /var/run/docker.sock:/var/run/docker.sock \
            aquasec/trivy:latest image \
            --severity HIGH,CRITICAL \
            ${{ steps.build-image.outputs.image }}

  deploy:
    name: Deploy to ECS
    needs: build-and-push
    runs-on: ubuntu-latest
    steps:
      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v2
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ${{ env.AWS_REGION }}

      - name: Download task definition
        run: |
          aws ecs describe-task-definition \
            --task-definition ${{ env.ECS_SERVICE }} \
            --query taskDefinition > task-definition.json

      - name: Update task definition with new image
        id: task-def
        uses: aws-actions/amazon-ecs-render-task-definition@v1
        with:
          task-definition: task-definition.json
          container-name: ${{ env.CONTAINER_NAME }}
          image: ${{ needs.build-and-push.outputs.image }}

      - name: Deploy to ECS
        uses: aws-actions/amazon-ecs-deploy-task-definition@v1
        with:
          task-definition: ${{ steps.task-def.outputs.task-definition }}
          service: ${{ env.ECS_SERVICE }}
          cluster: ${{ env.ECS_CLUSTER }}
          wait-for-service-stability: true

      - name: Notify deployment status
        if: always()
        run: |
          if [ ${{ job.status }} == 'success' ]; then
            echo "✅ Deployment successful"
          else
            echo "❌ Deployment failed"
          fi
```

**Key features explained:**
- **Caching**: Node modules cached for faster builds
- **Security**: Secrets stored in GitHub Secrets
- **Testing gates**: Won't deploy if tests fail
- **Image scanning**: Trivy scans for vulnerabilities
- **Job dependencies**: Deploy only runs after successful build
- **Conditional execution**: Only builds on main branch
- **Output passing**: Image tag passed between jobs

---

### 7. Incident Handling & Debugging Scenario

**Question:** Your production application is down. Users report 502 Bad Gateway errors. Describe your incident response process.

**Answer:**

**Phase 1: Immediate Response (0-5 minutes)**

```bash
# 1. Acknowledge incident
# - Post in incident channel (Slack/PagerDuty)
# - Assign incident commander
# - Start incident timeline

# 2. Quick health checks
# Check application status
curl -I https://app.example.com
# Response: 502 Bad Gateway

# Check load balancer status (AWS)
aws elbv2 describe-target-health \
  --target-group-arn <arn>

# Output shows: unhealthy targets
```

**Phase 2: Diagnosis (5-15 minutes)**

```bash
# 3. Check backend services
kubectl get pods -n production
# See pods in CrashLoopBackOff

# 4. Check recent changes
git log --since="30 minutes ago" --oneline
# Recent deployment found

# 5. Check logs
kubectl logs <pod-name> --tail=100
# Error: "Connection to database refused"

# 6. Check database
kubectl get pods -n database
nc -zv database-host 5432
# Connection refused

# 7. Root cause identified
kubectl describe pod postgres-0
# Events show: PVC mounting failed, disk full
```

**Phase 3: Resolution (15-30 minutes)**

```bash
# 8. Immediate mitigation: Rollback deployment
kubectl rollout undo deployment/app -n production
kubectl rollout status deployment/app -n production

# 9. Fix root cause: Clean up disk space
kubectl exec -it postgres-0 -- df -h
# /data is 100% full

# Remove old WAL logs
kubectl exec -it postgres-0 -- bash
cd /data/pg_wal
ls -lht | tail -n 50  # Keep recent ones
rm -f 0000000100000*  # Remove old segments

# 10. Restart database
kubectl delete pod postgres-0
# StatefulSet will recreate it

# 11. Verify application recovery
kubectl get pods
curl https://app.example.com
# Returns 200 OK
```

**Phase 4: Communication**

```markdown
**Incident Update - RESOLVED**
Start: 14:32 UTC
End: 15:05 UTC
Duration: 33 minutes

**Impact:**
- 100% of users experienced 502 errors
- All API requests failed

**Root Cause:**
Database disk full (100%) preventing PostgreSQL from starting

**Resolution:**
1. Rolled back recent deployment (immediate mitigation)
2. Cleaned up old WAL logs (freed 15GB)
3. Restarted database pod
4. Verified service recovery

**Action Items:**
- [ ] Implement disk usage monitoring with alerts at 80%
- [ ] Configure automated WAL archival to S3
- [ ] Increase PVC size from 50GB to 100GB
- [ ] Schedule post-mortem meeting
```

**Phase 5: Post-Incident (Next day)**

```yaml
# Preventive measures implemented:

# 1. Monitoring alert
apiVersion: v1
kind: ConfigMap
metadata:
  name: prometheus-rules
data:
  disk-alert.yml: |
    groups:
    - name: disk
      rules:
      - alert: DiskSpaceWarning
        expr: (node_filesystem_avail_bytes / node_filesystem_size_bytes) < 0.2
        for: 5m
        labels:
          severity: warning

# 2. PVC resizing
kubectl patch pvc postgres-pvc -p '{"spec":{"resources":{"requests":{"storage":"100Gi"}}}}'

# 3. WAL archival configuration
# postgresql.conf
archive_mode = on
archive_command = 'aws s3 cp %p s3://db-backups/wal/%f'
wal_keep_size = 1GB
```

**Incident Handling Principles I Follow:**
1. **Communicate early and often** - Keep stakeholders informed
2. **Stabilize first, investigate later** - Quick mitigation over perfect fix
3. **Document everything** - Maintain incident timeline
4. **Blameless post-mortem** - Focus on systems, not people
5. **Prevent recurrence** - Implement monitoring and automation

---

### 8. Docker Networking & Multi-Container Setup

**Question:** Explain Docker networking modes. How would you set up a three-tier application (frontend, backend, database) using Docker Compose?

**Answer:**

**Docker Networking Modes:**

1. **Bridge (default)**: Isolated network, containers communicate via IP
2. **Host**: Container uses host's network directly (no isolation)
3. **None**: No networking, completely isolated
4. **Overlay**: Multi-host networking for Docker Swarm
5. **Macvlan**: Assigns MAC address, appears as physical device

**Three-Tier Application Setup:**

```yaml
version: '3.8'

services:
  # Frontend - React/Vue/Angular
  frontend:
    build:
      context: ./frontend
      dockerfile: Dockerfile
    ports:
      - "80:80"
    environment:
      - REACT_APP_API_URL=http://backend:3000
    depends_on:
      - backend
    networks:
      - frontend-network
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:80"]
      interval: 30s
      timeout: 10s
      retries: 3

  # Backend - Node.js/Python/Java API
  backend:
    build:
      context: ./backend
      dockerfile: Dockerfile
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=production
      - DATABASE_URL=postgresql://user:password@database:5432/myapp
      - REDIS_URL=redis://cache:6379
    depends_on:
      database:
        condition: service_healthy
      cache:
        condition: service_started
    networks:
      - frontend-network
      - backend-network
    volumes:
      - ./backend/logs:/app/logs
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:3000/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s

  # Database - PostgreSQL
  database:
    image: postgres:15-alpine
    environment:
      - POSTGRES_USER=user
      - POSTGRES_PASSWORD=password
      - POSTGRES_DB=myapp
    volumes:
      - postgres-data:/var/lib/postgresql/data
      - ./database/init.sql:/docker-entrypoint-initdb.d/init.sql
    networks:
      - backend-network
    restart: unless-stopped
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U user"]
      interval: 10s
      timeout: 5s
      retries: 5

  # Cache - Redis
  cache:
    image: redis:7-alpine
    command: redis-server --appendonly yes
    volumes:
      - redis-data:/data
    networks:
      - backend-network
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5

  # Nginx Reverse Proxy (Optional but recommended)
  nginx:
    image: nginx:alpine
    ports:
      - "443:443"
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro
      - ./nginx/ssl:/etc/nginx/ssl:ro
    depends_on:
      - frontend
    networks:
      - frontend-network
    restart: unless-stopped

networks:
  frontend-network:
    driver: bridge
    ipam:
      config:
        - subnet: 172.20.0.0/16
  backend-network:
    driver: bridge
    internal: true  # No external access for security
    ipam:
      config:
        - subnet: 172.21.0.0/16

volumes:
  postgres-data:
    driver: local
  redis-data:
    driver: local
```

**Key Design Decisions:**

1. **Network Segmentation:**
   - Frontend network: Public-facing services
   - Backend network: Internal services only (database, cache)
   - Database not directly accessible from frontend

2. **Health Checks:**
   - All services have health checks
   - Backend waits for database to be healthy

3. **Data Persistence:**
   - Named volumes for database and cache
   - Survives container restarts

4. **Security:**
   - Backend network is internal (no external access)
   - Secrets should be managed via Docker secrets or external tools
   - Database not exposed to host

**Commands to manage:**

```bash
# Start all services
docker-compose up -d

# View logs
docker-compose logs -f backend

# Scale backend
docker-compose up -d --scale backend=3

# Check health
docker-compose ps

# Stop all services
docker-compose down

# Remove volumes too
docker-compose down -v
```

**Production Improvements:**

```yaml
# Use secrets instead of environment variables
secrets:
  db_password:
    file: ./secrets/db_password.txt

services:
  backend:
    secrets:
      - db_password
    environment:
      - DATABASE_PASSWORD_FILE=/run/secrets/db_password
```

---

### 9. Terraform Module Design & Infrastructure as Code

**Question:** Design a reusable Terraform module for an AWS VPC with public and private subnets. Explain your approach to module organization.

**Answer:**

**Module Structure:**

```
terraform-aws-vpc/
├── main.tf           # Main VPC resources
├── variables.tf      # Input variables
├── outputs.tf        # Output values
├── versions.tf       # Provider versions
├── README.md         # Documentation
└── examples/
    └── complete/
        ├── main.tf
        └── variables.tf
```

**1. versions.tf** - Lock provider versions

```hcl
terraform {
  required_version = ">= 1.0"
  
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}
```

**2. variables.tf** - Define inputs

```hcl
variable "vpc_name" {
  description = "Name of the VPC"
  type        = string
}

variable "vpc_cidr" {
  description = "CIDR block for VPC"
  type        = string
  default     = "10.0.0.0/16"
}

variable "availability_zones" {
  description = "List of availability zones"
  type        = list(string)
}

variable "public_subnet_cidrs" {
  description = "CIDR blocks for public subnets"
  type        = list(string)
}

variable "private_subnet_cidrs" {
  description = "CIDR blocks for private subnets"
  type        = list(string)
}

variable "enable_nat_gateway" {
  description = "Enable NAT Gateway for private subnets"
  type        = bool
  default     = true
}

variable "single_nat_gateway" {
  description = "Use single NAT Gateway for all AZs (cost saving)"
  type        = bool
  default     = false
}

variable "enable_dns_hostnames" {
  description = "Enable DNS hostnames in VPC"
  type        = bool
  default     = true
}

variable "tags" {
  description = "Tags to apply to all resources"
  type        = map(string)
  default     = {}
}
```

**3. main.tf** - Core infrastructure

```hcl
# VPC
resource "aws_vpc" "main" {
  cidr_block           = var.vpc_cidr
  enable_dns_hostnames = var.enable_dns_hostnames
  enable_dns_support   = true

  tags = merge(
    var.tags,
    {
      Name = var.vpc_name
    }
  )
}

# Internet Gateway
resource "aws_internet_gateway" "main" {
  vpc_id = aws_vpc.main.id

  tags = merge(
    var.tags,
    {
      Name = "${var.vpc_name}-igw"
    }
  )
}

# Public Subnets
resource "aws_subnet" "public" {
  count                   = length(var.public_subnet_cidrs)
  vpc_id                  = aws_vpc.main.id
  cidr_block              = var.public_subnet_cidrs[count.index]
  availability_zone       = var.availability_zones[count.index]
  map_public_ip_on_launch = true

  tags = merge(
    var.tags,
    {
      Name = "${var.vpc_name}-public-${var.availability_zones[count.index]}"
      Tier = "Public"
    }
  )
}

# Private Subnets
resource "aws_subnet" "private" {
  count             = length(var.private_subnet_cidrs)
  vpc_id            = aws_vpc.main.id
  cidr_block        = var.private_subnet_cidrs[count.index]
  availability_zone = var.availability_zones[count.index]

  tags = merge(
    var.tags,
    {
      Name = "${var.vpc_name}-private-${var.availability_zones[count.index]}"
      Tier = "Private"
    }
  )
}

# Elastic IPs for NAT Gateways
resource "aws_eip" "nat" {
  count  = var.enable_nat_gateway ? (var.single_nat_gateway ? 1 : length(var.availability_zones)) : 0
  domain = "vpc"

  tags = merge(
    var.tags,
    {
      Name = "${var.vpc_name}-nat-eip-${count.index + 1}"
    }
  )

  depends_on = [aws_internet_gateway.main]
}

# NAT Gateways
resource "aws_nat_gateway" "main" {
  count         = var.enable_nat_gateway ? (var.single_nat_gateway ? 1 : length(var.availability_zones)) : 0
  allocation_id = aws_eip.nat[count.index].id
  subnet_id     = aws_subnet.public[count.index].id

  tags = merge(
    var.tags,
    {
      Name = "${var.vpc_name}-nat-${count.index + 1}"
    }
  )

  depends_on = [aws_internet_gateway.main]
}

# Public Route Table
resource "aws_route_table" "public" {
  vpc_id = aws_vpc.main.id

  tags = merge(
    var.tags,
    {
      Name = "${var.vpc_name}-public-rt"
    }
  )
}

# Public Route to Internet Gateway
resource "aws_route" "public_internet" {
  route_table_id         = aws_route_table.public.id
  destination_cidr_block = "0.0.0.0/0"
  gateway_id             = aws_internet_gateway.main.id
}

# Associate Public Subnets with Public Route Table
resource "aws_route_table_association" "public" {
  count          = length(var.public_subnet_cidrs)
  subnet_id      = aws_subnet.public[count.index].id
  route_table_id = aws_route_table.public.id
}

# Private Route Tables (one per AZ for high availability)
resource "aws_route_table" "private" {
  count  = length(var.private_subnet_cidrs)
  vpc_id = aws_vpc.main.id

  tags = merge(
    var.tags,
    {
      Name = "${var.vpc_name}-private-rt-${var.availability_zones[count.index]}"
    }
  )
}

# Private Routes to NAT Gateways
resource "aws_route" "private_nat" {
  count                  = var.enable_nat_gateway ? length(var.private_subnet_cidrs) : 0
  route_table_id         = aws_route_table.private[count.index].id
  destination_cidr_block = "0.0.0.0/0"
  nat_gateway_id         = var.single_nat_gateway ? aws_nat_gateway.main[0].id : aws_nat_gateway.main[count.index].id
}

# Associate Private Subnets with Private Route Tables
resource "aws_route_table_association" "private" {
  count          = length(var.private_subnet_cidrs)
  subnet_id      = aws_subnet.private[count.index].id
  route_table_id = aws_route_table.private[count.index].id
}
```

**4. outputs.tf** - Export values

```hcl
output "vpc_id" {
  description = "VPC ID"
  value       = aws_vpc.main.id
}

output "vpc_cidr" {
  description = "VPC CIDR block"
  value       = aws_vpc.main.cidr_block
}

output "public_subnet_ids" {
  description = "List of public subnet IDs"
  value       = aws_subnet.public[*].id
}

output "private_subnet_ids" {
  description = "List of private subnet IDs"
  value       = aws_subnet.private[*].id
}

output "nat_gateway_ids" {
  description = "List of NAT Gateway IDs"
  value       = aws_nat_gateway.main[*].id
}

output "internet_gateway_id" {
  description = "Internet Gateway ID"
  value       = aws_internet_gateway.main.id
}
```

**5. Usage Example:**

```hcl
# examples/complete/main.tf
module "vpc" {
  source = "../../"  # Or from registry: "terraform-aws-modules/vpc/aws"

  vpc_name           = "production-vpc"
  vpc_cidr           = "10.0.0.0/16"
  availability_zones = ["us-east-1a", "us-east-1b", "us-east-1c"]
  
  public_subnet_cidrs  = ["10.0.1.0/24", "10.0.2.0/24", "10.0.3.0/24"]
  private_subnet_cidrs = ["10.0.11.0/24", "10.0.12.0/24", "10.0.13.0/24"]
  
  enable_nat_gateway = true
  single_nat_gateway = false  # High availability
  
  tags = {
    Environment = "production"
    ManagedBy   = "Terraform"
    Team        = "DevOps"
  }
}

# Use module outputs
resource "aws_instance" "app" {
  ami           = "ami-12345678"
  instance_type = "t3.micro"
  subnet_id     = module.vpc.private_subnet_ids[0]
  
  tags = {
    Name = "app-server"
  }
}
```

**Module Design Best Practices:**

1. **Validation:** Add variable validation
```hcl
variable "vpc_cidr" {
  validation {
    condition     = can(cidrhost(var.vpc_cidr, 0))
    error_message = "Must be valid IPv4 CIDR."
  }
}
```

2. **Sensible Defaults:** Provide defaults for optional variables
3. **Clear Outputs:** Export all useful values
4. **Documentation:** Comprehensive README with examples
5. **Versioning:** Use semantic versioning for module releases
6. **Testing:** Include terratest or terraform validate tests

---

### 10. Automation Scripting Challenge

**Question:** Write a Bash script that monitors a service and restarts it if it's down. Include logging and notification features.

**Answer:**

```bash
#!/bin/bash

################################################################################
# Service Monitor Script
# Description: Monitors a systemd service and restarts if down
# Usage: ./service-monitor.sh <service-name>
################################################################################

set -euo pipefail  # Exit on error, undefined vars, pipe failures

# Configuration
SERVICE_NAME="${1:-}"
LOG_FILE="/var/log/service-monitor-${SERVICE_NAME}.log"
MAX_LOG_SIZE=10485760  # 10MB
SLACK_WEBHOOK="${SLACK_WEBHOOK_URL:-}"  # Set via environment variable
CHECK_INTERVAL=60  # seconds
MAX_RESTART_ATTEMPTS=3
RESTART_COOLDOWN=300  # 5 minutes

# Colors for terminal output
RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
NC='\033[0m'  # No Color

################################################################################
# Functions
################################################################################

log() {
    local level="$1"
    shift
    local message="$*"
    local timestamp=$(date '+%Y-%m-%d %H:%M:%S')
    echo -e "${timestamp} [${level}] ${message}" | tee -a "${LOG_FILE}"
}

log_info() {
    log "INFO" "$*"
}

log_warn() {
    log "WARN" "${YELLOW}$*${NC}"
}

log_error() {
    log "ERROR" "${RED}$*${NC}"
}

log_success() {
    log "SUCCESS" "${GREEN}$*${NC}"
}

# Rotate log file if too large
rotate_logs() {
    if [[ -f "${LOG_FILE}" ]]; then
        local size=$(stat -f%z "${LOG_FILE}" 2>/dev/null || stat -c%s "${LOG_FILE}" 2>/dev/null)
        if [[ ${size} -gt ${MAX_LOG_SIZE} ]]; then
            log_info "Rotating log file (size: ${size} bytes)"
            mv "${LOG_FILE}" "${LOG_FILE}.$(date +%Y%m%d-%H%M%S)"
            touch "${LOG_FILE}"
        fi
    fi
}

# Send Slack notification
send_slack_notification() {
    local status="$1"
    local message="$2"
    
    if [[ -z "${SLACK_WEBHOOK}" ]]; then
        return 0
    fi
    
    local color="good"
    [[ "${status}" == "error" ]] && color="danger"
    [[ "${status}" == "warning" ]] && color="warning"
    
    local payload=$(cat <<EOF
{
    "attachments": [
        {
            "color": "${color}",
            "title": "Service Monitor Alert",
            "text": "${message}",
            "fields": [
                {
                    "title": "Service",
                    "value": "${SERVICE_NAME}",
                    "short": true
                },
                {
                    "title": "Host",
                    "value": "$(hostname)",
                    "short": true
                },
                {
                    "title": "Time",
                    "value": "$(date '+%Y-%m-%d %H:%M:%S')",
                    "short": true
                }
            ]
        }
    ]
}
EOF
    )
    
    curl -X POST -H 'Content-type: application/json' \
        --data "${payload}" \
        "${SLACK_WEBHOOK}" \
        --silent --output /dev/null || log_warn "Failed to send Slack notification"
}

# Check if service is running
is_service_running() {
    systemctl is-active --quiet "${SERVICE_NAME}"
}

# Check if service exists
service_exists() {
    systemctl list-unit-files "${SERVICE_NAME}.service" &>/dev/null
}

# Restart service with retry logic
restart_service() {
    local attempt=1
    
    while [[ ${attempt} -le ${MAX_RESTART_ATTEMPTS} ]]; do
        log_warn "Attempting to restart ${SERVICE_NAME} (attempt ${attempt}/${MAX_RESTART_ATTEMPTS})"
        
        if systemctl restart "${SERVICE_NAME}"; then
            log_success "Successfully restarted ${SERVICE_NAME}"
            send_slack_notification "good" "Service ${SERVICE_NAME} was down and has been successfully restarted"
            return 0
        else
            log_error "Failed to restart ${SERVICE_NAME} (attempt ${attempt}/${MAX_RESTART_ATTEMPTS})"
            ((attempt++))
            [[ ${attempt} -le ${MAX_RESTART_ATTEMPTS} ]] && sleep 10
        fi
    done
    
    log_error "Failed to restart ${SERVICE_NAME} after ${MAX_RESTART_ATTEMPTS} attempts"
    send_slack_notification "error" "CRITICAL: Failed to restart ${SERVICE_NAME} after ${MAX_RESTART_ATTEMPTS} attempts. Manual intervention required!"
    return 1
}

# Get service status information
get_service_info() {
    local status=$(systemctl status "${SERVICE_NAME}" --no-pager 2>&1 || true)
    local memory=$(systemctl show "${SERVICE_NAME}" --property=MemoryCurrent --value 2>/dev/null || echo "N/A")
    local uptime=$(systemctl show "${SERVICE_NAME}" --property=ActiveEnterTimestamp --value 2>/dev/null || echo "N/A")
    
    log_info "Service Status: ${status}"
    log_info "Memory Usage: ${memory}"
    log_info "Uptime: ${uptime}"
}

# Validate prerequisites
validate_prerequisites() {
    # Check if running as root
    if [[ $EUID -ne 0 ]]; then
        log_error "This script must be run as root or with sudo"
        exit 1
    fi
    
    # Check if service name provided
    if [[ -z "${SERVICE_NAME}" ]]; then
        log_error "Usage: $0 <service-name>"
        exit 1
    fi
    
    # Check if service exists
    if ! service_exists; then
        log_error "Service ${SERVICE_NAME} does not exist"
        exit 1
    fi
    
    # Create log file if doesn't exist
    touch "${LOG_FILE}" || {
        log_error "Cannot create log file ${LOG_FILE}"
        exit 1
    }
}

# Cleanup function
cleanup() {
    log_info "Stopping service monitor for ${SERVICE_NAME}"
    exit 0
}

################################################################################
# Main Monitoring Loop
################################################################################

main() {
    validate_prerequisites
    
    # Set up signal handlers
    trap cleanup SIGINT SIGTERM
    
    log_info "Starting service monitor for ${SERVICE_NAME}"
    log_info "Check interval: ${CHECK_INTERVAL} seconds"
    
    local restart_count=0
    local last_restart_time=0
    
    while true; do
        rotate_logs
        
        if ! is_service_running; then
            log_error "${SERVICE_NAME} is not running!"
            get_service_info
            
            # Check if we're in cooldown period
            local current_time=$(date +%s)
            local time_since_restart=$((current_time - last_restart_time))
            
            if [[ ${time_since_restart} -lt ${RESTART_COOLDOWN} ]]; then
                log_warn "In cooldown period. Waiting ${RESTART_COOLDOWN} seconds between restarts"
                send_slack_notification "warning" "Service ${SERVICE_NAME} is down but in cooldown period"
            else
                if restart_service; then
                    restart_count=$((restart_count + 1))
                    last_restart_time=$(date +%s)
                    log_info "Total restarts since monitor started: ${restart_count}"
                else
                    log_error "Restart failed. Monitoring will continue..."
                fi
            fi
        else
            # Service is running fine
            if [[ $(($(date +%s) % 3600)) -eq 0 ]]; then
                # Log health status every hour
                log_success "${SERVICE_NAME} is running normally"
                get_service_info
            fi
        fi
        
        sleep "${CHECK_INTERVAL}"
    done
}

# Run main function
main
```

**Usage Examples:**

```bash
# 1. Basic usage
sudo ./service-monitor.sh nginx

# 2. With Slack notifications
export SLACK_WEBHOOK_URL="https://hooks.slack.com/services/YOUR/WEBHOOK/URL"
sudo ./service-monitor.sh nginx

# 3. Run as systemd service for persistence
cat > /etc/systemd/system/nginx-monitor.service <<EOF
[Unit]
Description=Nginx Service Monitor
After=network.target

[Service]
Type=simple
User=root
ExecStart=/usr/local/bin/service-monitor.sh nginx
Restart=always
RestartSec=10
Environment="SLACK_WEBHOOK_URL=https://hooks.slack.com/services/YOUR/WEBHOOK"

[Install]
WantedBy=multi-user.target
EOF

systemctl daemon-reload
systemctl enable nginx-monitor
systemctl start nginx-monitor
```

**Advanced Version with Email Notifications:**

```bash
# Add this function for email support
send_email_alert() {
    local subject="$1"
    local body="$2"
    local recipient="${ALERT_EMAIL:-admin@example.com}"
    
    echo "${body}" | mail -s "${subject}" "${recipient}" 2>/dev/null || \
        log_warn "Failed to send email alert"
}

# Call in restart_service function
send_email_alert "Service Alert: ${SERVICE_NAME}" \
    "Service ${SERVICE_NAME} on $(hostname) was down and has been restarted at $(date)"
```

**Key Features:**
- Automatic service restart with retry logic
- Comprehensive logging with rotation
- Slack/email notifications
- Cooldown period to prevent restart loops
- Detailed service status information
- Can run as systemd service for persistence
- Error handling and validation
- Signal handling for clean shutdown

---

### 11. Experience Question: Past Project Deep Dive

**Question:** Describe a challenging DevOps project you've worked on. What was the problem, your approach, and the outcome?

**Answer:**

**Project: Migrating Monolithic Application to Microservices with Zero Downtime**

**Context:**
At my previous role, we had a monolithic Node.js application serving 50,000+ daily active users. The application was:
- Difficult to scale (had to scale entire app for one feature)
- Long deployment times (30+ minutes)
- Frequent downtime during releases
- Single point of failure

**The Challenge:**
Migrate to microservices architecture while:
- Maintaining 99.9% uptime
- Not disrupting user experience
- Training team on new technologies
- Limited budget for infrastructure

**My Approach:**

**Phase 1: Assessment & Planning (2 weeks)**
```yaml
# Service breakdown analysis
Monolith Components:
  - User Authentication → Separate service (high security)
  - Payment Processing → Separate service (PCI compliance)
  - Notifications → Separate service (can scale independently)
  - Core API → Keep initially, break down later
  - Admin Dashboard → Lower priority

Infrastructure Requirements:
  - Kubernetes cluster (EKS)
  - Service mesh (Istio) for traffic management
  - Centralized logging (ELK stack)
  - Distributed tracing (Jaeger)
  - API Gateway (Kong)
```

**Phase 2: Infrastructure Setup (3 weeks)**

```hcl
# Terraform configuration for EKS cluster
module "eks" {
  source  = "terraform-aws-modules/eks/aws"
  version = "~> 19.0"

  cluster_name    = "production-eks"
  cluster_version = "1.27"

  vpc_id     = module.vpc.vpc_id
  subnet_ids = module.vpc.private_subnet_ids

  eks_managed_node_groups = {
    general = {
      desired_size = 3
      min_size     = 2
      max_size     = 10
      instance_types = ["t3.large"]
      
      labels = {
        role = "general"
      }
      
      tags = {
        Environment = "production"
      }
    }
  }
}
```

**Phase 3: Strangler Pattern Implementation (8 weeks)**

Instead of big-bang migration, used strangler pattern:

```nginx
# Kong API Gateway routing
# Week 1: Route /auth to new service, rest to monolith
location /api/auth {
    proxy_pass http://auth-service:3000;
}

location /api {
    proxy_pass http://monolith:8080;
}

# Week 2: Add payment service
location /api/payment {
    proxy_pass http://payment-service:3000;
}

# Week 4: Add notifications
location /api/notifications {
    proxy_pass http://notification-service:3000;
}
```

**Phase 4: Database Separation (Ongoing)**

```sql
-- Step 1: Database replication
-- Set up read replicas for each microservice

-- Step 2: Dual writes
-- Monolith writes to both old and new tables
BEGIN TRANSACTION;
  -- Write to monolith DB
  INSERT INTO users (name, email) VALUES ('John', 'john@example.com');
  
  -- Also write to auth service DB
  INSERT INTO auth_db.users (name, email) VALUES ('John', 'john@example.com');
COMMIT;

-- Step 3: Verify data consistency
-- Step 4: Switch reads to new DB
-- Step 5: Remove dual writes
```

**Phase 5: CI/CD Pipeline Per Service**

```yaml
# .github/workflows/auth-service.yml
name: Auth Service CI/CD

on:
  push:
    branches: [main]
    paths:
      - 'services/auth/**'

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Build and test
        working-directory: ./services/auth
        run: |
          npm ci
          npm test
          npm run lint
      
      - name: Build Docker image
        run: |
          docker build -t auth-service:${{ github.sha }} ./services/auth
      
      - name: Deploy to staging
        run: |
          kubectl set image deployment/auth-service \
            auth-service=auth-service:${{ github.sha }} \
            -n staging
      
      - name: Run smoke tests
        run: ./scripts/smoke-test.sh staging auth-service
      
      - name: Deploy to production (canary)
        run: |
          # Deploy 10% traffic to new version
          kubectl apply -f k8s/canary/auth-service.yaml
```

**Challenges & Solutions:**

**Challenge 1: Data Consistency**
- Problem: Payment data split between services caused inconsistencies
- Solution: Implemented saga pattern with compensating transactions
```javascript
// Payment saga coordinator
class PaymentSaga {
  async execute(order) {
    try {
      // Step 1: Reserve inventory
      await inventoryService.reserve(order.items);
      
      // Step 2: Process payment
      await paymentService.charge(order.total);
      
      // Step 3: Update order status
      await orderService.complete(order.id);
    } catch (error) {
      // Compensate in reverse order
      await orderService.fail(order.id);
      await paymentService.refund(order.total);
      await inventoryService.release(order.items);
    }
  }
}
```

**Challenge 2: Monitoring Distributed System**
- Problem: Lost visibility when moving from monolith
- Solution: Implemented distributed tracing and centralized logging
```yaml
# Jaeger for distributed tracing
apiVersion: apps/v1
kind: Deployment
metadata:
  name: jaeger
spec:
  template:
    spec:
      containers:
      - name: jaeger
        image: jaegertracing/all-in-one:latest
        env:
        - name: COLLECTOR_ZIPKIN_HTTP_PORT
          value: "9411"
```

**Challenge 3: Testing Microservices Locally**
- Problem: Developers struggled with running 5+ services locally
- Solution: Created docker-compose for local development
```yaml
# docker-compose.dev.yml
version: '3.8'
services:
  auth-service:
    build: ./services/auth
    ports: ["3001:3000"]
    volumes: ["./services/auth:/app"]
    command: npm run dev

  payment-service:
    build: ./services/payment
    ports: ["3002:3000"]
    volumes: ["./services/payment:/app"]
    command: npm run dev

  # ... other services
```

**Results & Impact:**

**Performance Improvements:**
- Deployment time: 30 min → 5 min (83% reduction)
- API response time: 500ms → 150ms (70% improvement)
- Downtime: 2 hours/month → 5 minutes/month (99.9% uptime achieved)

**Scalability:**
- Payment service scaled independently during peak hours
- Auth service handled 3x traffic increase during marketing campaign
- Cost optimization: 40% reduction by rightsizing services

**Developer Experience:**
- PR-to-production time: 2 days → 4 hours
- Bugs in production: 15/month → 3/month
- Team velocity increased by 60%

**Business Impact:**
- Supported Black Friday with zero downtime
- Enabled new features to launch 2x faster
- Reduced AWS costs by $3,000/month

**Lessons Learned:**

1. **Start Small**: Don't migrate everything at once
2. **Monitoring First**: Set up observability before migration
3. **Team Training**: Invested 2 weeks in Kubernetes training
4. **Documentation**: Maintained architecture decision records (ADRs)
5. **Rollback Plan**: Always had a way to revert changes

**What I'd Do Differently:**
- Start with service mesh (Istio) from day one
- Implement contract testing (Pact) earlier
- Set up cost monitoring from the beginning (we overspent initially)

This project taught me that successful DevOps is not just about tools—it's about process, communication, and incremental improvement.

---

### 12. Deployment Strategy & Rollback

**Question:** Explain different deployment strategies (blue-green, canary, rolling). When would you use each? How do you implement a safe rollback?

**Answer:**

**Deployment Strategies Comparison:**

### 1. Rolling Deployment (Default Kubernetes)

**When to Use:**
- Standard updates with low risk
- When you can tolerate brief mixed versions
- Limited infrastructure resources

**Pros:**
- No additional infrastructure needed
- Gradual rollout reduces risk
- Built into Kubernetes

**Cons:**
- Both versions run simultaneously
- Rollback takes time
- No instant traffic switching

**Implementation:**

```yaml
# Kubernetes Deployment with Rolling Update
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
spec:
  replicas: 10
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 2        # Max 2 extra pods during update
      maxUnavailable: 1  # Max 1 pod down during update
  template:
    spec:
      containers:
      - name: app
        image: myapp:v2
        readinessProbe:   # Critical for rolling updates
          httpGet:
            path: /health
            port: 8080
          initialDelaySeconds: 5
          periodSeconds: 5
        livenessProbe:
          httpGet:
            path: /health
            port: 8080
          initialDelaySeconds: 15
          periodSeconds: 10
```

**Rollback Process:**
```bash
# View rollout status
kubectl rollout status deployment/my-app

# Rollback to previous version
kubectl rollout undo deployment/my-app

# Rollback to specific revision
kubectl rollout undo deployment/my-app --to-revision=2

# View rollout history
kubectl rollout history deployment/my-app
```

---

### 2. Blue-Green Deployment

**When to Use:**
- Zero-downtime requirements
- Need instant rollback capability
- Sufficient infrastructure resources
- Database changes are backward compatible

**Pros:**
- Instant traffic switch
- Instant rollback
- Full testing in production environment
- Zero downtime

**Cons:**
- Doubles infrastructure costs temporarily
- Database migrations challenging
- Requires load balancer support

**Implementation:**

```yaml
# Blue Deployment (Current Production)
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app-blue
  labels:
    app: my-app
    version: blue
spec:
  replicas: 3
  selector:
    matchLabels:
      app: my-app
      version: blue
  template:
    metadata:
      labels:
        app: my-app
        version: blue
    spec:
      containers:
      - name: app
        image: myapp:v1

---
# Green Deployment (New Version)
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app-green
  labels:
    app: my-app
    version: green
spec:
  replicas: 3
  selector:
    matchLabels:
      app: my-app
      version: green
  template:
    metadata:
      labels:
        app: my-app
        version: green
    spec:
      containers:
      - name: app
        image: myapp:v2

---
# Service (Switch between blue and green)
apiVersion: v1
kind: Service
metadata:
  name: my-app-service
spec:
  selector:
    app: my-app
    version: blue  # Change to 'green' to switch traffic
  ports:
  - port: 80
    targetPort: 8080
```

**Automated Blue-Green with Script:**

```bash
#!/bin/bash
# blue-green-deploy.sh

set -e

NAMESPACE="production"
APP_NAME="my-app"
NEW_VERSION="$1"
CURRENT_COLOR=$(kubectl get svc ${APP_NAME}-service -n ${NAMESPACE} -o jsonpath='{.spec.selector.version}')
NEW_COLOR=$([ "$CURRENT_COLOR" == "blue" ] && echo "green" || echo "blue")

echo "Current version: $CURRENT_COLOR"
echo "Deploying to: $NEW_COLOR"

# Deploy new version
kubectl set image deployment/${APP_NAME}-${NEW_COLOR} \
  app=${APP_NAME}:${NEW_VERSION} \
  -n ${NAMESPACE}

# Wait for rollout
kubectl rollout status deployment/${APP_NAME}-${NEW_COLOR} -n ${NAMESPACE}

# Run smoke tests
echo "Running smoke tests on ${NEW_COLOR}..."
./smoke-tests.sh ${NEW_COLOR}

# Switch traffic
echo "Switching traffic to ${NEW_COLOR}..."
kubectl patch svc ${APP_NAME}-service \
  -n ${NAMESPACE} \
  -p "{\"spec\":{\"selector\":{\"version\":\"${NEW_COLOR}\"}}}"

echo "Deployment successful!"
echo "To rollback, run:"
echo "kubectl patch svc ${APP_NAME}-service -n ${NAMESPACE} -p '{\"spec\":{\"selector\":{\"version\":\"${CURRENT_COLOR}\"}}}'"
```

**Instant Rollback:**
```bash
# Simply switch the service back
kubectl patch svc my-app-service -p '{"spec":{"selector":{"version":"blue"}}}'
# Traffic instantly goes back to old version
```

---

### 3. Canary Deployment

**When to Use:**
- High-risk changes
- Need gradual traffic shift
- Want real user feedback before full rollout
- A/B testing scenarios

**Pros:**
- Gradual risk mitigation
- Real user feedback
- Can test with specific user segments
- Easy to abort

**Cons:**
- More complex to implement
- Requires sophisticated routing
- Monitoring must be excellent
- Longer deployment time

**Implementation with Istio:**

```yaml
# Deployment v1 (Stable)
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app-v1
spec:
  replicas: 9
  selector:
    matchLabels:
      app: my-app
      version: v1
  template:
    metadata:
      labels:
        app: my-app
        version: v1
    spec:
      containers:
      - name: app
        image: myapp:v1

---
# Deployment v2 (Canary)
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app-v2
spec:
  replicas: 1  # Start with 10% traffic
  selector:
    matchLabels:
      app: my-app
      version: v2
  template:
    metadata:
      labels:
        app: my-app
        version: v2
    spec:
      containers:
      - name: app
        image: myapp:v2

---
# Istio VirtualService for traffic splitting
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: my-app
spec:
  hosts:
  - my-app
  http:
  - match:
    - headers:
        user-type:
          exact: beta-tester  # Route beta testers to canary
    route:
    - destination:
        host: my-app
        subset: v2
      weight: 100
  - route:
    - destination:
        host: my-app
        subset: v1
      weight: 90  # 90% to stable
    - destination:
        host: my-app
        subset: v2
      weight: 10  # 10% to canary

---
# DestinationRule
apiVersion: networking.istio.io/v1beta1
kind: DestinationRule
metadata:
  name: my-app
spec:
  host: my-app
  subsets:
  - name: v1
    labels:
      version: v1
  - name: v2
    labels:
      version: v2
```

**Progressive Canary Rollout:**

```bash
#!/bin/bash
# progressive-canary.sh

APP="my-app"
NAMESPACE="production"
WEIGHTS=(10 25 50 75 100)  # Progressive traffic percentages
INTERVAL=600  # 10 minutes between stages

for WEIGHT in "${WEIGHTS[@]}"; do
    echo "Shifting ${WEIGHT}% traffic to canary..."
    
    # Update VirtualService
    kubectl apply -f - <<EOF
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: ${APP}
  namespace: ${NAMESPACE}
spec:
  hosts:
  - ${APP}
  http:
  - route:
    - destination:
        host: ${APP}
        subset: v1
      weight: $((100 - WEIGHT))
    - destination:
        host: ${APP}
        subset: v2
      weight: ${WEIGHT}
EOF

    # Monitor metrics
    echo "Monitoring for ${INTERVAL} seconds..."
    ./monitor-canary.sh ${APP} ${WEIGHT} ${INTERVAL}
    
    # Check if error rate is acceptable
    ERROR_RATE=$(./get-error-rate.sh ${APP} v2)
    if (( $(echo "$ERROR_RATE > 1.0" | bc -l) )); then
        echo "Error rate too high! Rolling back..."
        ./rollback-canary.sh ${APP}
        exit 1
    fi
    
    echo "Stage ${WEIGHT}% successful. Waiting before next stage..."
    sleep ${INTERVAL}
done

echo "Canary deployment successful! Cleaning up v1..."
kubectl delete deployment ${APP}-v1 -n ${NAMESPACE}
```

---

**Rollback Strategy Matrix:**

| Strategy | Rollback Speed | Rollback Method | Complexity |
|----------|---------------|-----------------|------------|
| Rolling | Minutes | `kubectl rollout undo` | Low |
| Blue-Green | Seconds | Switch service selector | Medium |
| Canary | Variable | Shift traffic back to stable | High |

**General Rollback Best Practices:**

```yaml
# 1. Always maintain deployment history
spec:
  revisionHistoryLimit: 10  # Keep last 10 revisions

# 2. Use semantic versioning tags
image: myapp:v2.1.0  # Not 'latest'

# 3. Implement health checks
readinessProbe:
  httpGet:
    path: /health
    port: 8080
  failureThreshold: 3
  periodSeconds: 10

# 4. Set resource limits to prevent cascading failures
resources:
  limits:
    cpu: "1"
    memory: "1Gi"
  requests:
    cpu: "500m"
    memory: "512Mi"

# 5. Use PodDisruptionBudgets
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: my-app-pdb
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: my-app
```

**Automated Rollback Triggers:**

```yaml
# ArgoCD automated rollback on failure
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: my-app
spec:
  replicas: 10
  strategy:
    canary:
      steps:
      - setWeight: 10
      - pause: {duration: 10m}
      - setWeight: 50
      - pause: {duration: 10m}
      analysis:
        templates:
        - templateName: error-rate
        args:
        - name: service-name
          value: my-app
      # Auto-rollback if error rate > 1%
      antiAffinity:
        requiredDuringSchedulingIgnoredDuringExecution: {}
```

**My Recommendation:**
- **Development/Staging**: Rolling updates (simple, cost-effective)
- **Production (Low Risk)**: Rolling with careful monitoring
- **Production (Medium Risk)**: Blue-Green for instant rollback
- **Production (High Risk/New Feature)**: Canary with progressive rollout
- **Critical Systems**: Blue-Green + Canary hybrid

The key is having excellent monitoring and automated rollback triggers in place before deploying.

---

## Preparation Tips

1. **Practice hands-on**: Set up these scenarios in a local environment
2. **Know your projects**: Be ready to discuss specific examples from your portfolio
3. **Understand trade-offs**: Every solution has pros/cons—be ready to discuss them
4. **Stay current**: Review recent updates in tools you mentioned (Terraform, Kubernetes, GitHub Actions)
5. **Ask questions**: Show curiosity about their infrastructure and challenges

Good luck with your interview! 🚀
