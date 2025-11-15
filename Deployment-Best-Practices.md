# Ansible Automation Platform Deployment - Best Practices

## **Architecture Overview**

A standard Red Hat Ansible Automation Platform deployment includes automation controller for the control plane, automation mesh for distributed work, private automation hub for content management, and Event-Driven Ansible for event handling.

### **Recommended Architecture Components**

1. **Automation Controller Cluster** (2 nodes minimum for HA)
2. **Execution Nodes** (2+ per controller cluster)
3. **Private Automation Hub** (2 nodes for HA)
4. **Event-Driven Ansible Controller** (single node)
5. **PostgreSQL Database** (managed or external)
6. **Optional Hop Nodes** (for network segmentation)

## **EC2 Instance Sizing Requirements**

### **Control/Hybrid Nodes**

- **RAM:** 16 GB minimum
- **CPUs:** 4 minimum
- **Storage:** 40 GB minimum (with 20 GB allocated to /var/lib/awx for execution environments)

### **Execution Nodes**

- **RAM:** 16 GB minimum (scale based on forks: 1 GB per 10 forks + 2 GB for controller)
- **CPUs:** 4 minimum
- **Storage:** 40 GB minimum

**Example:** If forks = 400, you need 42 GB RAM

### **Automation Hub Nodes**

- **RAM:** 8 GB minimum (16 GB recommended for production)
- **CPUs:** 2 minimum (4+ recommended)
- **Storage:** 60 GB minimum (40 GB dedicated to /var/lib/pulp)

### **Event-Driven Ansible Controller**

- **RAM:** 16 GB
- **CPUs:** 4
- **Storage:** 40 GB minimum
- Supports up to 12 simultaneous activations by default

### **Hop Nodes**

- **RAM:** 16 GB
- **CPUs:** 4
- **Storage:** 40 GB

## **Database Requirements**

**PostgreSQL 13** is required with the following specifications:

- Use Amazon RDS for managed PostgreSQL or self-managed EC2 instance
- For AWS RDS: minimum 20 GB storage, gp3 or io1 volume type
- IOPS performance: Test with FIO tool to ensure adequate performance

**PostgreSQL Tuning (for standalone database):**

```
max_connections = 1024
shared_buffers = (total_memory * 0.3)
work_mem = (total_memory * 0.03)
maintenance_work_mem = (total_memory * 0.04)
```

## **AWS-Specific Best Practices**

### **1. VPC and Network Design**

- Create dedicated VPC with appropriate CIDR blocks
- Use separate subnets for:
    - Controller nodes
    - Execution nodes
    - Private Automation Hub
    - Event-Driven Ansible
    - Database tier
- Configure security groups for required ports
- Use Application Load Balancer (ALB) in front of controller nodes

### **2. Storage Considerations**

- Use **gp3 EBS volumes** for cost-effective performance
- Use **io2 Block Express** for high-IOPS database workloads
- For HA Automation Hub: Configure **Amazon EFS** or **FSx for shared /var/lib/pulp storage**

### **3. High Availability Setup**

- Deploy controllers across multiple Availability Zones
- Use AWS RDS Multi-AZ for database HA
- Implement ALB with health checks
- Use Amazon EFS for shared storage (Automation Hub HA)

### **4. Operating System**

- **Red Hat Enterprise Linux 8.8 or later** (64-bit)
- Or **Red Hat Enterprise Linux 9.0 or later** (64-bit)
- Fully update RHEL before installation to prevent errors

### **5. EC2 Instance Type Recommendations**

For **Control/Execution Nodes:**

- `m5.xlarge` (4 vCPU, 16 GB RAM) - minimum
- `m5.2xlarge` (8 vCPU, 32 GB RAM) - recommended for production
- `m5.4xlarge` (16 vCPU, 64 GB RAM) - high workload

For **Automation Hub:**

- `m5.large` (2 vCPU, 8 GB RAM) - minimum
- `m5.xlarge` (4 vCPU, 16 GB RAM) - recommended

For **Database (if self-managed):**

- `m5.xlarge` or use **RDS db.m5.xlarge** minimum

## **Deployment Process**

### **Option 1: AWS Marketplace Subscription**

Purchase Ansible Automation Platform subscription from AWS Marketplace - counts toward AWS committed spend and integrates with AWS billing

### **Option 2: Self-Managed Deployment**

1. **Prepare Infrastructure:**
    
    - Launch EC2 instances with appropriate sizing
    - Configure VPC, subnets, and security groups
    - Set up RDS PostgreSQL instance or self-managed DB
    - Configure EFS for Automation Hub (if HA)
2. **Prerequisites:**
    
    - Configure NTP client on all nodes
    - Ensure root access via sudo
    - Create Red Hat Registry Service Account
3. **Download Installer:**
    
    - Get the setup bundle from Red Hat Customer Portal
    - Transfer to a control machine with network access to all nodes
4. **Configure Inventory File:**
    
    - Edit the inventory file with node details
    - Specify database credentials
    - Configure automation mesh topology
    - Set passwords and certificates
5. **Run Installation:**
    
    ```bash
    ./setup.sh
    ```
    

### **Example Inventory Configuration**

```ini
[automationcontroller]
controller1.example.com
controller2.example.com

[automationcontroller:vars]
peers=execution_nodes

[execution_nodes]
execution1.example.com
execution2.example.com

[automationhub]
hub1.example.com
hub2.example.com

[automationeda]
eda1.example.com

[database]
# Leave empty if using external database

[all:vars]
admin_password='YourSecurePassword'
pg_host='your-rds-endpoint.rds.amazonaws.com'
pg_port=5432
pg_database='awx'
pg_username='awx'
pg_password='YourDBPassword'
```

## **Post-Installation Configuration**

1. **Configure AWS Integration:**
    
    - Set up AWS credentials in Automation Controller
    - Import AWS dynamic inventory scripts
    - Configure AWS collections from Automation Hub
2. **Set Up Load Balancer:**
    
    - Create ALB targeting controller nodes
    - Configure health checks
    - Set up SSL/TLS certificates
3. **Backup Strategy:**
    
    - Use AWS Backup for EBS snapshots
    - Configure RDS automated backups
    - Implement configuration-as-code for settings
4. **Monitoring:**
    
    - Enable CloudWatch for EC2 metrics
    - Configure automation controller logging
    - Set up centralized logging (optional)

## **Additional Resources**

- Use the **ansible-content-lab/aws_ansible_deployment** collection from GitHub for automated deployment
- Reference Red Hat's official documentation for detailed inventory file variables
- Consider Red Hat Ansible Automation Platform Service on AWS for fully managed option

This architecture provides a production-ready, highly available Ansible Automation Platform deployment on AWS that follows Red Hat's best practices and leverages AWS native services for scalability and reliability.