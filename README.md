# Terraform-Based 3-Tier Application Deployment on AWS with CI/CD

# Objective

This project recreates a complete 3-tier application architecture on AWS using Terraform (Infrastructure as Code).

The project includes:

- VPC
- Public and Private Subnets
- Route Tables
- Internet Gateway
- NAT Gateway
- Security Groups
- Bastion Host
- Private Application Server
- RDS Database
- CI/CD using GitHub Actions
- Monitoring using Grafana (Bonus)

---

# Architecture Diagram

```text
                    Internet
                        |
                +----------------+
                | Internet GW    |
                +----------------+
                        |
                 Public Subnet
                        |
                +----------------+
                | Bastion Host   |
                | Nginx Frontend |
                +----------------+
                        |
                   NAT Gateway
                        |
        --------------------------------
        |                              |
 Private App Subnet             Private DB Subnet
        |                              |
+----------------+            +----------------+
| Backend Server |            | RDS MySQL DB  |
| Node.js App    |            | MySQL Database|
+----------------+            +----------------+
```

---

# Technologies Used

| Technology | Purpose |
|---|---|
| AWS | Cloud Infrastructure |
| Terraform | Infrastructure as Code |
| EC2 | Virtual Machines |
| RDS MySQL | Database |
| GitHub Actions | CI/CD |
| Nginx | Reverse Proxy |
| Node.js | Backend Application |
| Grafana | Monitoring |
| Prometheus | Metrics Collection |

---

# Project Structure

```text
terraform-3tier-app/
│
├── .github/
│   └── workflows/
│       └── deploy.yml
│
├── terraform/
│   ├── provider.tf
│   ├── variables.tf
│   ├── outputs.tf
│   ├── main.tf
│   ├── terraform.tfvars
│   │
│   └── modules/
│       ├── vpc/
│       ├── subnet/
│       ├── security-group/
│       ├── ec2/
│       ├── rds/
│       └── nat-gateway/
│
├── app/
│   ├── frontend/
│   └── backend/
│
├── screenshots/
│
└── README.md
```

---

# Step 1: Install Terraform

Install Terraform on Ubuntu:

```bash
sudo apt update

sudo apt install -y gnupg software-properties-common curl

curl -fsSL https://apt.releases.hashicorp.com/gpg | sudo apt-key add -

sudo apt-add-repository \
"deb [arch=amd64] https://apt.releases.hashicorp.com $(lsb_release -cs) main"

sudo apt update

sudo apt install terraform -y
```

Verify installation:

```bash
terraform -v
```

---

# Step 2: Configure AWS CLI

Install AWS CLI:

```bash
sudo apt install awscli -y
```

Configure AWS credentials:

```bash
aws configure
```

Provide:

```text
AWS Access Key
AWS Secret Access Key
AWS Region
Output Format
```

Verify:

```bash
aws sts get-caller-identity
```

---

# Step 3: Create Terraform Provider

## terraform/provider.tf

```hcl
provider "aws" {
  region = var.aws_region
}
```

---

# Step 4: Define Variables

## terraform/variables.tf

```hcl
variable "aws_region" {
  default = "ap-south-1"
}

variable "vpc_cidr" {
  default = "10.0.0.0/16"
}
```

---

# Step 5: Create VPC

## terraform/modules/vpc/main.tf

```hcl
resource "aws_vpc" "main" {

  cidr_block = var.vpc_cidr

  tags = {
    Name = "3tier-vpc"
  }
}
```

---

# Step 6: Create Subnets

```hcl
resource "aws_subnet" "public_subnet" {

  vpc_id = aws_vpc.main.id

  cidr_block = "10.0.1.0/24"

  map_public_ip_on_launch = true

  tags = {
    Name = "public-subnet"
  }
}

resource "aws_subnet" "private_app_subnet" {

  vpc_id = aws_vpc.main.id

  cidr_block = "10.0.2.0/24"

  tags = {
    Name = "private-app-subnet"
  }
}

resource "aws_subnet" "private_db_subnet" {

  vpc_id = aws_vpc.main.id

  cidr_block = "10.0.3.0/24"

  tags = {
    Name = "private-db-subnet"
  }
}
```

---

# Step 7: Create Internet Gateway

```hcl
resource "aws_internet_gateway" "igw" {

  vpc_id = aws_vpc.main.id

  tags = {
    Name = "3tier-igw"
  }
}
```

---

# Step 8: Create NAT Gateway

```hcl
resource "aws_eip" "nat_eip" {

  domain = "vpc"
}

resource "aws_nat_gateway" "nat" {

  allocation_id = aws_eip.nat_eip.id

  subnet_id = aws_subnet.public_subnet.id

  tags = {
    Name = "3tier-nat"
  }
}
```

---

# Step 9: Configure Route Tables

## Public Route Table

```hcl
resource "aws_route_table" "public_rt" {

  vpc_id = aws_vpc.main.id

  route {

    cidr_block = "0.0.0.0/0"

    gateway_id = aws_internet_gateway.igw.id
  }
}
```

## Private Route Table

```hcl
resource "aws_route_table" "private_rt" {

  vpc_id = aws_vpc.main.id

  route {

    cidr_block = "0.0.0.0/0"

    nat_gateway_id = aws_nat_gateway.nat.id
  }
}
```

---

# Step 10: Create Security Groups

## Bastion Security Group

```hcl
resource "aws_security_group" "bastion_sg" {

  name = "bastion-sg"

  vpc_id = aws_vpc.main.id

  ingress {

    from_port = 22

    to_port = 22

    protocol = "tcp"

    cidr_blocks = ["YOUR_IP/32"]
  }

  egress {

    from_port = 0

    to_port = 0

    protocol = "-1"

    cidr_blocks = ["0.0.0.0/0"]
  }
}
```

---

## App Server Security Group

```hcl
resource "aws_security_group" "app_sg" {

  name = "app-sg"

  vpc_id = aws_vpc.main.id

  ingress {

    from_port = 5000

    to_port = 5000

    protocol = "tcp"

    security_groups = [aws_security_group.bastion_sg.id]
  }
}
```

---

## Database Security Group

```hcl
resource "aws_security_group" "db_sg" {

  name = "db-sg"

  vpc_id = aws_vpc.main.id

  ingress {

    from_port = 3306

    to_port = 3306

    protocol = "tcp"

    security_groups = [aws_security_group.app_sg.id]
  }
}
```

---

# Step 11: Create Bastion Host

```hcl
resource "aws_instance" "bastion" {

  ami = "ami-xxxxxxxx"

  instance_type = "t2.micro"

  subnet_id = aws_subnet.public_subnet.id

  vpc_security_group_ids = [
    aws_security_group.bastion_sg.id
  ]

  key_name = "mykey"

  tags = {
    Name = "bastion-host"
  }
}
```

---

# Step 12: Create Private Application Server

```hcl
resource "aws_instance" "app_server" {

  ami = "ami-xxxxxxxx"

  instance_type = "t2.micro"

  subnet_id = aws_subnet.private_app_subnet.id

  vpc_security_group_ids = [
    aws_security_group.app_sg.id
  ]

  key_name = "mykey"

  tags = {
    Name = "private-app-server"
  }
}
```

---

# Step 13: Create RDS Database

```hcl
resource "aws_db_instance" "mysql" {

  allocated_storage = 20

  engine = "mysql"

  instance_class = "db.t3.micro"

  username = "admin"

  password = "StrongPassword123"

  db_name = "appdb"

  skip_final_snapshot = true

  vpc_security_group_ids = [
    aws_security_group.db_sg.id
  ]
}
```

---

# Step 14: Initialize Terraform

```bash
terraform init
```

---

# Step 15: Validate Terraform

```bash
terraform validate
```

---

# Step 16: Terraform Plan

```bash
terraform plan
```

---

# Step 17: Apply Infrastructure

```bash
terraform apply
```

Type:

```text
yes
```

Terraform will create:

- VPC
- Subnets
- Route Tables
- NAT Gateway
- EC2 Instances
- RDS Database
- Security Groups

---

# Step 18: Connect to Bastion Host

```bash
ssh -i mykey.pem ubuntu@BASTION_PUBLIC_IP
```

---

# Step 19: Connect to Private Application Server

```bash
ssh ubuntu@PRIVATE_APP_IP
```

---

# Step 20: Install Node.js on App Server

```bash
sudo apt update

curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -

sudo apt install nodejs -y
```

Verify:

```bash
node -v
npm -v
```

---

# Step 21: Clone Application Repository

```bash
git clone https://github.com/your-username/app.git
```

Go to project:

```bash
cd app
```

Install dependencies:

```bash
npm install
```

---

# Step 22: Configure Environment Variables

Create `.env`:

```bash
nano .env
```

Add:

```env
DB_HOST=RDS_ENDPOINT
DB_USER=admin
DB_PASSWORD=StrongPassword123
DB_NAME=appdb
PORT=5000
```

---

# Step 23: Run Application

Install PM2:

```bash
sudo npm install -g pm2
```

Run app:

```bash
pm2 start app.js
```

Save PM2:

```bash
pm2 save
```

Enable startup:

```bash
pm2 startup
```

---

# Step 24: Install Nginx

```bash
sudo apt install nginx -y
```

---

# Step 25: Configure Reverse Proxy

```bash
sudo nano /etc/nginx/sites-available/app
```

Add:

```nginx
server {

    listen 80;

    server_name _;

    location / {

        proxy_pass http://PRIVATE_APP_IP:5000;

        proxy_http_version 1.1;

        proxy_set_header Upgrade $http_upgrade;

        proxy_set_header Connection keep-alive;

        proxy_set_header Host $host;

        proxy_cache_bypass $http_upgrade;
    }
}
```

Enable config:

```bash
sudo ln -s /etc/nginx/sites-available/app /etc/nginx/sites-enabled/
```

Remove default:

```bash
sudo rm /etc/nginx/sites-enabled/default
```

Test:

```bash
sudo nginx -t
```

Restart:

```bash
sudo systemctl restart nginx
```

---

# Step 26: Test Application

Open browser:

```text
http://BASTION_PUBLIC_IP
```

Expected Output:

```text
3-Tier Application Running Successfully
```

---

# Step 27: Configure GitHub Actions CI/CD

## Create GitHub Repository

Push code:

```bash
git init

git add .

git commit -m "Terraform 3-tier app"

git remote add origin https://github.com/username/repository.git

git push -u origin main
```

---

# Step 28: Add GitHub Secrets

Go to:

```text
GitHub Repository
→ Settings
→ Secrets and Variables
→ Actions
```

Add:

| Secret Name | Value |
|---|---|
| AWS_ACCESS_KEY_ID | AWS Access Key |
| AWS_SECRET_ACCESS_KEY | AWS Secret Key |
| EC2_HOST | Bastion Public IP |
| EC2_USER | ubuntu |
| SSH_PRIVATE_KEY | Private SSH Key |

---

# Step 29: Create GitHub Actions Workflow

## .github/workflows/deploy.yml

```yaml
name: Deploy 3-Tier Application

on:
  push:
    branches:
      - main

jobs:

  terraform:

    runs-on: ubuntu-latest

    steps:

    - name: Checkout Code
      uses: actions/checkout@v4

    - name: Setup Terraform
      uses: hashicorp/setup-terraform@v3

    - name: Configure AWS Credentials
      uses: aws-actions/configure-aws-credentials@v4

      with:
        aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
        aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
        aws-region: ap-south-1

    - name: Terraform Init
      run: terraform init

    - name: Terraform Validate
      run: terraform validate

    - name: Terraform Plan
      run: terraform plan

    - name: Terraform Apply
      run: terraform apply -auto-approve
```

---

# Step 30: Auto Deploy Application

Add deployment step:

```yaml
- name: Deploy Application

  uses: appleboy/ssh-action@master

  with:

    host: ${{ secrets.EC2_HOST }}

    username: ${{ secrets.EC2_USER }}

    key: ${{ secrets.SSH_PRIVATE_KEY }}

    script: |
      cd app
      git pull
      npm install
      pm2 restart all
```

---

# Step 31: Install Grafana (Bonus)

Install Docker:

```bash
sudo apt install docker.io -y
```

Run Grafana:

```bash
docker run -d \
-p 3000:3000 \
--name grafana \
grafana/grafana
```

Access Grafana:

```text
http://SERVER_IP:3000
```

Default Login:

```text
Username: admin
Password: admin
```

---

# Step 32: Install Prometheus

```bash
docker run -d \
-p 9090:9090 \
--name prometheus \
prom/prometheus
```

---

# Step 33: Screenshots

## VPC Overview

![VPC](screenshots/vpc.png)

---

## Subnets

![Subnets](screenshots/subnets.png)

---

## NAT Gateway

![NAT Gateway](screenshots/nat-gateway.png)

---

## Security Groups

![Security Groups](screenshots/security-groups.png)

---

## EC2 Instances

![EC2](screenshots/ec2.png)

---

## RDS Database

![RDS](screenshots/rds.png)

---

## Terraform Apply Output

![Terraform Apply](screenshots/terraform-apply.png)

---

## GitHub Actions Workflow

![GitHub Actions](screenshots/github-actions.png)

---

## Application Running

![Application](screenshots/application-output.png)

---

## Grafana Dashboard

![Grafana](screenshots/grafana-dashboard.png)

---

# Useful Terraform Commands

## Initialize

```bash
terraform init
```

## Validate

```bash
terraform validate
```

## Plan

```bash
terraform plan
```

## Apply

```bash
terraform apply
```

## Destroy

```bash
terraform destroy
```

---

# Final Result

Successfully deployed:

- AWS Infrastructure using Terraform
- 3-Tier Architecture
- Bastion Host
- Private Application Server
- RDS Database
- GitHub Actions CI/CD
- Monitoring using Grafana and Prometheus

All infrastructure is automated using Infrastructure as Code (IaC) best practices.

---
