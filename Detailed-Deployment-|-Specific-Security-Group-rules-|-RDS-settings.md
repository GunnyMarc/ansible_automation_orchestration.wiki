## Detailed breakdown of the AWS prerequisite steps, such as the specific Security Group rules and the recommended RDS settings

### 1. VPC and Subnet Infrastructure

Your foundation must be a highly available VPC.

- **VPC:** Create one VPC (e.g., `vpc-aap`).
    
- **Availability Zones (AZs):** Use at least two, preferably three (e.g., `us-east-1a`, `us-east-1b`, `us-east-1c`).
    
- **Public Subnets:** Create one public subnet in each AZ.
    
    - **Purpose:** This is where your Application Load Balancer (ALB) will live.
        
    - **Routing:** These subnets must have a route table that points `0.0.0.0/0` to an **Internet Gateway (IGW)**.
        
- **Private Subnets:** Create one private subnet in each AZ.
    
    - **Purpose:** This is where all your EC2 instances (Controllers, Hubs, Execution Nodes) and your RDS database will live.
        
    - **Routing:** These subnets must have a route table that points `0.0.0.0/0` to a **NAT Gateway**. (The NAT Gateway itself should be placed in one of your public subnets). This allows your instances to access the internet for Red Hat subscriptions and package downloads without being publicly exposed.
        

---

### 2. Amazon RDS for PostgreSQL Settings

This is the most critical component for a resilient cluster. Do not use the default settings.

- **Engine:** Choose **PostgreSQL**.
    
- **Version:** Red Hat supports recent versions. As of now, **PostgreSQL 15** or **16** is a robust choice.
    
- **Templates:** Select **Production**.
    
- **Availability & Durability:**
    
    - **Deployment:** Select **Multi-AZ DB instance (Standby)**. This is the _single most important setting_ for high availability. It creates a synchronous standby instance in a different AZ and handles all replication and failover automatically.
        
- **Instance Configuration:**
    
    - **Class:** Start with a `db.m6g.large` or `db.m5.large`. You can scale this up later if needed.
        
    - **Storage:** Use **General Purpose SSD (gp3)**.
        
    - **Allocated Storage:** Start with at least **100 GiB**.
        
    - **Storage Autoscaling:** **Enable storage autoscaling**. This will prevent you from running out of disk space, which would bring down the entire platform.
        
- **Connectivity:**
    
    - **VPC:** Select the `vpc-aap` you created.
        
    - **Subnet Group:** The RDS installer will create a new DB subnet group. Ensure this group _only_ includes your **private subnets**.
        
    - **Public Access:** **Set to "No"**. This is a critical security step. The database should never be reachable from the internet.
        
    - **Security Group:** Choose "Create new" (e.g., `sg-database`) or attach an existing one. We will define the rules for this in the next section.
        
- **Database Authentication:**
    
    - **Authentication:** Choose **Password authentication**.
        
- **Initial Database:**
    
    - **Database Name:** Create your initial database (e.g., `aapdb`).
        
    - **Master Username/Password:** Securely note the master username and password. You will need these for the Ansible installer `inventory` file.
        
- **Backup & Maintenance:**
    
    - **Automated Backups:** **Enable** them.
        
    - **Backup Retention:** Set to a reasonable period (e.g., **7 to 14 days**).
        
    - **Auto Minor Version Upgrade:** **Enable** this to stay patched.
        

---

### 3. Security Group (Firewall) Rules

This is the most complex part. The best practice is to use a "least-privilege" model where each component (role) has its own Security Group (SG) that only allows _exactly_ the traffic it needs.

Here are the SGs you should create and the rules for each.

#### `sg-alb` (Attached to your Application Load Balancer)

- **Inbound:**
    
    - `HTTPS (443)` from your users' IP range (e.g., `YOUR_COMPANY_IP/32`) or `0.0.0.0/0` if it's fully public.
        
    - `HTTP (80)` from the same source (this rule is for redirecting to HTTPS).
        
- **Outbound:**
    
    - `HTTPS (443)` to `sg-controller`. (This allows the ALB to talk to the controller nodes).
        

#### `sg-controller` (Attached to your 3+ Controller EC2s)

- **Inbound:**
    
    - `HTTPS (443)` from `sg-alb` (for web UI/API traffic).
        
    - `SSH (22)` from your admin/bastion IP (for setup and maintenance).
        
    - `TCP (27199)` from `sg-controller` (from itself, for the Receptor control mesh).
        
    - `TCP (8052)` from `sg-execution` (for execution nodes to call back with job status).
        
- **Outbound:**
    
    - `PostgreSQL (5432)` to `sg-database` (to connect to RDS).
        
    - `SSH (22)` to `sg-execution` (for the installer to set up execution nodes).
        
    - `HTTPS (443)` to the Internet (`0.0.0.0/0`) (for Red Hat subscriptions, content downloads).
        
    - `TCP (27199)` to `sg-controller` (to itself, for the Receptor mesh).
        
    - `HTTPS (443)` to `sg-hub` (if used, to pull collections).
        

#### `sg-execution` (Attached to your Execution Node EC2s)

- **Inbound:**
    
    - `SSH (22)` from `sg-controller` (for the installer to set them up).
        
    - `SSH (22)` from your admin/bastion IP.
        
- **Outbound:**
    
    - `TCP (8052)` to `sg-controller` (for job status callbacks).
        
    - `HTTPS (443)` to `sg-hub` (if used, to pull collections from Hub).
        
    - `HTTPS (443) / HTTP (80)` to the Internet (`0.0.0.0/0`) (for packages).
        
    - **All ports/protocols** to your managed targets (e.g., `SSH (22)`, `WinRM (5986)`) as needed by your playbooks.
        

#### `sg-database` (Attached to your RDS Instance)

- **Inbound:**
    
    - `PostgreSQL (5432)` from `sg-controller` (for the main AAP application).
        
    - `PostgreSQL (5432)` from `sg-hub` (if you are also clustering Automation Hub, as it needs a DB).
        
- **Outbound:**
    
    - (Typically none needed, RDS manages this).
        

#### `sg-hub` (Attached to your Automation Hub EC2s)

- **Inbound:**
    
    - `HTTPS (443)` from your users/`sg-execution`/`sg-controller` (for accessing the Hub UI and content).
        
    - `SSH (22)` from your admin/bastion IP.
        
    - `NFS (2049)` from `sg-efs` (for the shared filesystem mount).
        
- **Outbound:**
    
    - `PostgreSQL (5432)` to `sg-database`.
        
    - `NFS (2049)` to `sg-efs`.
        
    - `HTTPS (443)` to the Internet (`0.0.0.0/0`) (to sync from https://www.google.com/search?q=console.redhat.com or other sources).
        

#### `sg-efs` (Attached to your EFS Mount Targets)

- **Inbound:**
    
    - `NFS (2049)` from `sg-hub` (and only `sg-hub`).
        
- **Outbound:**
    
    - (None needed).
        

### Summary of Security Groups

|**Security Group**|**Role**|**Inbound Source & Port**|**Outbound Destination & Port**|
|---|---|---|---|
|**`sg-alb`**|ALB|Users on 443|`sg-controller` on 443|
|**`sg-controller`**|Controllers|`sg-alb` on 443<br><br>  <br><br>`sg-controller` on 27199<br><br>  <br><br>`sg-execution` on 8052<br><br>  <br><br>Admin on 22|`sg-database` on 5432<br><br>  <br><br>`sg-execution` on 22<br><br>  <br><br>`sg-controller` on 27199<br><br>  <br><br>Internet on 443|
|**`sg-execution`**|Exec Nodes|`sg-controller` on 22<br><br>  <br><br>Admin on 22|`sg-controller` on 8052<br><br>  <br><br>Playbook Targets (various)<br><br>  <br><br>Internet on 443|
|**`sg-database`**|RDS DB|`sg-controller` on 5432<br><br>  <br><br>`sg-hub` on 5432|_Managed by AWS_|
|**`sg-hub`**|Hub Nodes|Users/Internal on 443<br><br>  <br><br>Admin on 22<br><br>  <br><br>`sg-efs` on 2049|`sg-database` on 5432<br><br>  <br><br>`sg-efs` on 2049<sbr>Internet on 443|
|**`sg-efs`**|EFS Mounts|`sg-hub` on 2049|_Managed by AWS_|

Export to Sheets

---

### 4. Application Load Balancer (ALB) Details

- **Certificate:** You _must_ have an SSL certificate. The easiest way is to provision a free one using **AWS Certificate Manager (ACM)** for your chosen DNS name (e.g., `ansible.yourdomain.com`).
    
- **Listeners:**
    
    - **HTTP (80):** Add a listener that **redirects** all traffic to HTTPS (443).
        
    - **HTTPS (443):** This is your main listener. It will use your ACM certificate and forward traffic to your controller target group.
        
- **Target Group (TG):**
    
    - **Name:** e.g., `tg-aap-controller`
        
    - **Type:** Instances
        
    - **Protocol/Port:** `HTTPS` on port `443`. (The installer will configure Nginx on the controller nodes to listen on 443).
        
    - **Health Check:** Set this to `HTTPS` and the path to `/api/v2/ping/`. A `200` response code indicates a healthy node.
        
    - **Attributes:** **Enable Stickiness**. This is recommended by Red Hat. Use a `cookie-based` stickiness with a `1 hour` duration.
        

---

### 5. IAM Roles for EC2

- **`iam-role-controller`:** Your controller nodes don't need many AWS permissions, but it's good practice to attach a role that has the `AmazonSSMManagedInstanceCore` policy. This allows you to use AWS Systems Manager to patch and manage the underlying RHEL instances.
    
- **`iam-role-execution`:** This is very important. This role should be attached to your **Execution Nodes**. It needs to have IAM permissions to manage any AWS resources your playbooks will touch.
    
    - **Example:** If your playbooks use the `aws_ec2` dynamic inventory plugin, this role will need `ec2:DescribeInstances` permissions.
        
    - **Example:** If your playbooks create S3 buckets, it will need `s3:CreateBucket`, etc.
        
    - **Best Practice:** Start with an empty role and add only the specific permissions your automation requires.
        

With these components in place, you will be ready to launch your RHEL EC2 instances and begin configuring the Ansible Automation Platform `inventory` file.