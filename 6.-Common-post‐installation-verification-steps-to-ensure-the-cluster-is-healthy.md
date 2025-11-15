Here is a checklist of common post-installation verification steps to confirm your clustered AAP on AWS is healthy and configured correctly.

I recommend performing these checks in order, starting from the outside (the load balancer) and moving inward.

---

### 1. Check the AWS Application Load Balancer (ALB)

This is your front door. If the ALB doesn't see your controller nodes as healthy, nothing else will work.

- **Action:** Go to the **EC2 service** in your AWS Console.
    
- Navigate to **Load Balancing** > **Target Groups**.
    
- Select the target group you created for your AAP controllers.
    
- Click the **"Targets"** tab.
    
- **What to look for:** The **"Status"** column for all your controller EC2 instances should say **`healthy`**.
    
- **Troubleshooting:** If they show `unhealthy`, it's almost always a **Security Group** issue.
    
    - Ensure your `sg-alb` (ALB Security Group) allows outbound traffic on port 443 to your `sg-controller` group.
        
    - Ensure your `sg-controller` (Controller Security Group) allows inbound traffic on port 443 from your `sg-alb` group.
        
    - Ensure the ALB health check is set to `HTTPS` and the path is `/api/v2/ping/`.
        

---

### 2. Verify the API Ping Endpoint

This is the quickest way to confirm the cluster is responding from both the outside (via the ALB) and from each node individually.

- **Action (External):** From your local machine (or any machine that can access the ALB), run this `curl` command. The `-k` flag is to ignore self-signed certs; you can remove it if you used a trusted CA.
    
    Bash
    
    ```
    curl -k https://ansible.yourdomain.com/api/v2/ping/
    ```
    
- **What to look for:** You should get a JSON response that lists all the controller nodes in your cluster, like this:
    
    JSON
    
    ```
    {
      "ha": true,
      "version": "4.6.0",
      "instances": [
        {
          "node": "ip-10-1-10-12.us-east-1.compute.internal",
          "heartbeat": "2025-11-15T18:10:00.000000Z",
          "capacity": 200
        },
        {
          "node": "ip-10-1-20-15.us-east-1.compute.internal",
          "heartbeat": "2025-11-15T18:10:01.000000Z",
          "capacity": 200
        },
        {
          "node": "ip-10-1-30-18.us-east-1.compute.internal",
          "heartbeat": "2025-11-15T18:10:02.000000Z",
          "capacity": 200
        }
      ],
      ...
    }
    ```
    
    If you see all your nodes listed, your cluster is up and the ALB is working.
    
- **Action (Internal):** `ssh` into **each** controller node one by one and run the same check against the local instance. This verifies the local service is running.
    
    Bash
    
    ```
    curl -k https://localhost/api/v2/ping/
    ```
    

---

### 3. Check the Controller User Interface

The UI provides the clearest view of how the cluster sees itself.

- **Action:** Log in to your AAP dashboard (e.g., `https://ansible.yourdomain.com`).
    
- In the left-hand navigation, go to **Administration** > **Instances**.
    
- **What to look for:** You should see all your controller and execution nodes listed.
    
    - The **"Status"** for all nodes should be **"Ready"** (it may say "Provisioning" for a moment first).
        
    - The **"Node Type"** should correctly show `control` or `execution`.
        
- **Troubleshooting:** If a node shows as **"Unavailable"** or **"Error"**, it means the other cluster members cannot communicate with it. This points to a failure in the Receptor mesh.
    

---

### 4. Check the Receptor Mesh (CLI)

Receptor is the communication mesh that connects all nodes. If the UI shows errors, this is the next place to look.

- **Action:** `ssh` into one of your **controller nodes**.
    
- Run the `receptorctl` command to check the mesh status.
    
    Bash
    
    ```
    sudo receptorctl --socket /var/run/awx-receptor/receptor.sock status
    ```
    
- **What to look for:** You should see all your controller and execution nodes listed under the **"Node ID"** and **"Connections"** sections.
    
- **Action:** You can also "ping" another node (e.g., an execution node) through the mesh.
    
    Bash
    
    ```
    # From a controller node:
    sudo receptorctl --socket /var/run/awx-receptor/receptor.sock ping ip-10-1-10-50.us-east-1.compute.internal
    ```
    
- **What to look for:** A successful `pong` response.
    
- **Troubleshooting:** If this fails, it's a firewall issue. The Receptor port (default `27199`) is being blocked between your controller (`sg-controller`) and execution (`sg-execution`) nodes.
    

---

### 5. Verify External Database (RDS) Connectivity

This final check confirms your controller nodes are _actually_ talking to your Amazon RDS instance and not to a leftover local database.

- **Action:** `ssh` into one of your **controller nodes**.
    
- You'll need the `pg_isready` utility, which is part of the PostgreSQL client. Install it if it's not present:
    
    Bash
    
    ```
    sudo dnf install postgresql -y
    ```
    
- Run the `pg_isready` command, pointing it at your **RDS endpoint URL**.
    
    Bash
    
    ```
    pg_isready -h your-rds-instance-endpoint.rds.amazonaws.com -p 5432 -U your_db_admin_user
    ```
    
- It will prompt for your database password.
    
- **What to look for:**
    
    - **Success:** `your-rds-instance-endpoint.rds.amazonaws.com:5432 - accepting connections`
        
    - **Failure:** `your-rds-instance-endpoint.rds.amazonaws.com:5432 - no response`
        
- **Troubleshooting:** A "no response" error is 99% of the time a **Security Group** issue. It means your `sg-controller` group is not allowed to make outbound connections to your `sg-database` group on port `5432`.
    

If all five of these checks pass, you have a fully functional, highly available, and correctly configured Ansible Automation Platform.

---

[This video demonstrates how to get started with Ansible Automation Platform 2](https://www.google.com/search?q=https://www.youtube.com/watch%3Fv%3DJc-bVfA-R-Y). This video can be helpful to see a visual walkthrough of the platform's basic components.