Deploying Ansible Automation Platform (AAP) on AWS EC2 VMs is a common and highly effective architecture. Following Red Hat's best practices ensures your deployment is scalable, highly available, and secure.

The core best practice is to move away from a single, all-in-one installation and adopt a **clustered, multi-node architecture with an external managed database.**

Here is a breakdown of the best practices and the high-level workflow to achieve this.

---

## Core Architectural Best Practices (Red Hat)

For a production-grade deployment on AWS, your architecture should be built on these key principles:

- **External Managed Database:** Do **not** run the PostgreSQL database on one of the controller EC2 instances. The best practice is to use **Amazon RDS for PostgreSQL**. This offloads all database management, patching, backups, and high availability to AWS.
    
- **High Availability (HA) Cluster:** Do not rely on a single EC2 instance for the control plane. You should deploy a cluster of at least **three Automation Controller** nodes. This ensures that the failure of a single instance does not bring down your automation.
    
- **Load Balancing:** Place your cluster of Automation Controller nodes behind an **AWS Application Load Balancer (ALB)**. The ALB will provide a single DNS endpoint, handle health checks, and distribute web and API traffic across your healthy controller nodes.
    
- **Separation of Planes:** A best-practice AAP deployment has two distinct planes:
    
    - **Control Plane:** A cluster of Automation Controller nodes (EC2) and potentially Automation Hub nodes (EC2). These nodes _manage_ the automation but do not _run_ it.
        
    - **Execution Plane:** A set of **Execution Nodes** (EC2). These are the workers that actually execute your playbooks. This separation is key for security (execution nodes can be in more restricted networks) and scalability (you can add or remove execution nodes as your job load changes).
        
- **Shared Storage (for HA Hub):** If you are deploying Automation Hub in a high-availability cluster, it requires a shared filesystem for its content (`/var/lib/pulp`). The standard AWS solution for this is **Amazon EFS** (Elastic File System), mounted via NFS to your Hub nodes.
    
- **Secure Networking (VPC):** Deploy all your components into a well-designed **Amazon VPC**.
    
    - **Private Subnets:** Your EC2 instances (Controllers, Hubs, Execution Nodes) and your RDS database should all be placed in private subnets, spread across multiple Availability Zones (AZs) for resilience.
        
    - **Public Subnets:** Your Application Load Balancer (ALB) will live in public subnets to be accessible.
        
    - **Security Groups:** Use strict Security Group rules to control traffic. For example, only the ALB should be ableD to talk to the controllers on port 443, and only the controller nodes should be able to talk to the RDS database on port 5432.
        
- **IAM Roles:** Do not use static AWS access keys on your EC2 instances. Assign **IAM Roles** to your EC2 instances. This is especially important for your execution nodes, which may need permissions to perform tasks like querying for a dynamic EC2 inventory or managing other AWS resources.
    

---

## High-Level Deployment Workflow

Here are the high-level steps to build this presence:

### 1. Prepare the AWS Infrastructure

Before you even download the Ansible installer, you must build the foundation.

- **VPC:** Create your VPC with public and private subnets across at least two (preferably three) Availability Zones.
    
- **Database:** Launch your **Amazon RDS for PostgreSQL** instance. Make sure it's in a private subnet and note its **endpoint URL**, **database name**, **username**, and **password**.
    
- **Load Balancer:** Create your **Application Load Balancer (ALB)**. Create a target group for your future controller nodes (e.g., forwarding to port 443).
    
- **Shared Storage (If needed):** Create an **Amazon EFS** file system if you plan to cluster Automation Hub.
    
- **Security Groups:** Create the necessary security groups for your ALB, controllers, execution nodes, and database.
    

### 2. Provision EC2 Instances

- Launch your RHEL (Red Hat Enterprise Linux) EC2 instances into your private subnets. You will need separate instances for:
    
    - Automation Controllers (e.g., 3x `t3.xlarge` or larger)
        
    - Automation Hubs (if used)
        
    - Execution Nodes
        
- Attach the IAM Roles you created to these instances.
    
- Ensure you have your Red Hat subscription credentials to register these systems.
    

### 3. Configure the AAP Installer

- Download the Ansible Automation Platform installer bundle from the [Red Hat Customer Portal](https://access.redhat.com/) onto your primary controller node.
    
- Unpack the installer. The most important file you will edit is the `inventory` file.
    

### 4. The `inventory` File: Your Architectural Blueprint

This file is where you tell the Red Hat installer _how_ to build your architecture. You will **not** use the default settings. Instead, you will:

- Define your node groups (which EC2 instances are controllers, which are execution nodes, etc.).
    
- Provide all the connection details for your external Amazon RDS database.
    

> **Example `inventory` file snippet:**
> 
> Ini, TOML
> 
> ```
> [automationcontroller]
> controller1.example.com
> controller2.example.com
> controller3.example.com
> ```

> [execution_nodes] execnode1.example.com execnode2.example.com

> [all:vars]
> 
> # This tells the installer NOT to install a local database
> 
> pg_host='your-rds-instance-endpoint.rds.amazonaws.com' pg_port='5432' pg_database='your_aap_db_name' pg_username='your_db_admin_user' pg_password='your_db_password' pg_sslmode='prefer'

> # This points to the DNS name of your ALB
> 
> automation_controller_host='ansible.yourdomain.com'

### 5. Run the Installer

- Once your `inventory` file is complete, run the `./setup.sh` script from the installer directory.
    
- The Ansible installer will read your `inventory` file and proceed to:
    
    - Connect to all the nodes you defined.
        
    - Install the necessary software (Automation Controller, Automation Hub).
        
    - Configure the cluster to point to your external Amazon RDS database.
        
    - Set up the clustering between the controller nodes.
        

### 6. Post-Installation

- Configure your DNS `ansible.yourdomain.com` A-record to point to your Application Load Balancer.
    
- Access the AAP interface via your browser. You should be directed to the login page, served by your HA cluster.
    
- Log in and verify the cluster health and configuration in the administration settings.
    

---

This approach gives you a resilient, scalable, and supportable Ansible Automation Platform presence on AWS that adheres to Red Hat's best practices.