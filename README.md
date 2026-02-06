# Task4: Terraform-based Strapi Deployment on AWS

This project demonstrates the deployment of a **Strapi application** on AWS using **Terraform** and **Docker**, with a well-architected network setup (VPC, subnets, NAT, route tables, security groups) and an **Application Load Balancer (ALB)**.

---

## **Project Overview**

The goal of this project was to automate the deployment of a Strapi application on AWS EC2 instances using Terraform, while following best practices for networking, security, and scalability.

Key components used:

- **Terraform**: Infrastructure as code to provision AWS resources.
- **AWS EC2**: Virtual server to host the Strapi application.
- **VPC, Subnets, Route Tables, NAT Gateway**: Secure and controlled networking.
- **Security Groups**: Access control for SSH, HTTP, and Strapi ports.
- **Docker**: Containerize the Strapi application for consistent environment.
- **ALB (Application Load Balancer)**: To expose the application to the internet safely.

---

## **Infrastructure Details**

### **1. VPC & Subnets**
- **VPC (Virtual Private Cloud)**: Isolated network in AWS for deploying resources.
- **Public Subnets**: Subnets with direct internet access via an Internet Gateway.
- **Private Subnets**: Subnets without direct internet access. Instances here can access internet through NAT Gateway.
  
### **2. Internet Gateway & NAT Gateway**
- **Internet Gateway**: Allows public subnet resources to access the internet.
- **NAT Gateway**: Allows private subnet instances to initiate outbound internet traffic securely (for updates, downloads).

### **3. Route Tables**
- Configured **public route table** to route 0.0.0.0/0 traffic to Internet Gateway.
- Associated **subnets** with appropriate route tables to control internet access.

### **4. Security Groups**
- **EC2 Security Group**: Allows SSH from your IP, and Strapi port (1337) from the ALB.
- **ALB Security Group**: Allows HTTP traffic (port 80) from anywhere.

---

## **Strapi Deployment with Docker**
- **Docker** is used to package the Strapi application with all its dependencies into a container.
- Benefits of Docker:
  - Ensures consistent runtime environment across machines.
  - Simplifies dependency management.
  - Makes application deployment faster and reproducible.
- Strapi is run inside the Docker container on the EC2 instance. The ALB forwards HTTP traffic to Strapi.

---

## **Terraform Setup**

Key Terraform resources:

- `aws_vpc`, `aws_subnet`, `aws_internet_gateway`, `aws_nat_gateway`
- `aws_route_table` and `aws_route_table_association`
- `aws_security_group`
- `aws_instance` for Strapi
- `aws_lb`, `aws_lb_target_group`, `aws_lb_listener` for ALB

Terraform variables (`.tfvars`) allow customization of:

- AWS region
- Instance type
- Key pair
- Allowed IPs for SSH

`user_data.sh` is used to **auto-install Docker** and start Strapi on EC2 boot.

---

## **Folder Structure**

Noor/
├── main.tf # Terraform main configuration
├── terraform.tfvars # Variables for environment differences
├── user_data.sh # EC2 user data script for Docker & Strapi
├── .terraform/ # Terraform state
└── my-project/ # Strapi application code

## **How to Run**

1. Install **Terraform** on your machine.
2. Update `terraform.tfvars` with your AWS region, key name, and IP.
3. Run:

```bash
terraform init
terraform plan
terraform apply

4  Once EC2 is up, Docker installs Strapi automatically.

5 Access the application via ALB DNS on port 80.

Outcome

Fully functional Strapi application deployed on AWS.

Scalable and secure architecture using VPC, subnets, NAT, and ALB.

Docker ensures the application environment is reproducible and consistent.

Infrastructure is completely automated using Terraform.

References

Terraform AWS Provider Documentation

Strapi Official Documentation

Docker Documentation







