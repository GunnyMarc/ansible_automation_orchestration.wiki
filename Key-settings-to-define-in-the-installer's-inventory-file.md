Here are the key settings for the `inventory` file. This file acts as the blueprint, telling the AAP installer exactly how to connect and configure all the AWS components you've built.

You'll edit the `inventory` file that comes with the AAP installer bundle. The most important sections are **node groups** (like `[automationcontroller]`) and the **`[all:vars]`** section, which defines global settings like your database and load balancer.

---

### 1. Node Group Definitions (Your EC2 Instances)

This is where you tell the installer which EC2 instances serve which role. You must use the **Private DNS names** of your EC2 instances (e.g., `ip-10-1-10-12.ec2.internal`), not their public or private IP addresses.

- **`[automationcontroller]`**: Lists all your controller nodes. Putting multiple nodes here is what creates the cluster.
    
- **`[execution_nodes]`**: Lists your dedicated execution nodes.
    
- **`[automationhub]`**: (If used) Lists your Automation Hub nodes.
    
- **`[database]`**: **Leave this group empty.** This is critical. By not defining any hosts here, you tell the installer _not_ to install a local PostgreSQL database, forcing it to use the external one you'll define in `[all:vars]`.
    

Ini, TOML

```
#
# List your controller nodes here using their AWS private DNS names
#
[automationcontroller]
ip-10-1-10-12.us-east-1.compute.internal
ip-10-1-20-15.us-east-1.compute.internal
ip-10-1-30-18.us-east-1.compute.internal

#
# List your execution nodes here
#
[execution_nodes]
ip-10-1-10-50.us-east-1.compute.internal
ip-10-1-20-55.us-east-1.compute.internal

#
# *** THIS IS IMPORTANT ***
# Leave this group empty to force the installer to use an external database
#
[database]

#
# (If used) List your hub nodes here
#
[automationhub]
ip-10-1-10-40.us-east-1.compute.internal

```

---

### 2. External Database Connection (Your RDS Instance)

This is the most important part for tying in RDS. You'll define these variables in the `[all:vars]` section at the bottom of the inventory file.

- **`pg_host`**: The **Endpoint URL** of your Amazon RDS PostgreSQL instance (e.g., `aap-db.c1k2x3y4z5.us-east-1.rds.amazonaws.com`).
    
- **`pg_port`**: The port you configured. This is almost always `5432`.
    
- **`pg_database`**: The initial database name you created (e.g., `aapdb`).
    
- **`pg_username`**: The master username for your RDS instance.
    
- **`pg_password`**: The master password.
    
    > **Important:** Do not store this in plain text. Use **Ansible Vault** to encrypt this password. You would set `pg_password: '{{ vault_pg_password }}'` and run the installer with `--ask-vault-pass`.
    
- **`pg_sslmode`**: Set this to `prefer` or `verify-full` to ensure encrypted communication to your RDS instance.
    

Ini, TOML

```
[all:vars]

#
# --- External PostgreSQL Database (Amazon RDS) Settings ---
#
pg_host='aap-db.c1k2x3y4z5.us-east-1.rds.amazonaws.com'
pg_port='5432'
pg_database='aapdb'
pg_username='aap_admin'
pg_password='YOUR_SUPER_SECRET_PASSWORD'  # <-- Use Ansible Vault for this!
pg_sslmode='prefer'

```

---

### 3. Load Balancer & Cluster Hostname

This tells the cluster what its "public-facing" name is, which is the DNS name of your **Application Load Balancer (ALB)**. This is also defined in `[all:vars]`.

- **`automation_controller_host`**: The public DNS name you created that points to your ALB (e.g., `ansible.yourdomain.com`). This ensures all nodes in the cluster identify themselves correctly and use the ALB for API calls.
    
- **`automation_hub_host`**: (If used) The public DNS name for your Automation Hub ALB (e.g., `hub.yourdomain.com`).
    

Ini, TOML

```
[all:vars]
# ... (all the database settings from above) ...

#
# --- Load Balancer (ALB) Settings ---
# This MUST be the DNS CNAME pointing to your AWS Application Load Balancer
#
automation_controller_host='ansible.yourdomain.com'

# (If used) The DNS CNAME for your Hub ALB
automation_hub_host='hub.yourdomain.com'
```

---

### 4. Cluster & Receptor Mesh Configuration

These settings, also in `[all:vars]` or under `[automationcontroller:vars]`, control how the cluster nodes and execution nodes talk to each other via the Receptor mesh.

- `receptor_listener_port`: The port for the mesh. The default is `27199`. You already allowed this in your `sg-controller` Security Group.
    
- `automation_controller_peers`: This tells execution nodes which controllers to connect to.
    
- `automation_controller_registry_groups`: This defines which nodes are part of the controller group.
    

For most standard HA setups, the installer's defaults for these are fine, but you'll need to ensure your `[execution_nodes:vars]` are set to register with the controllers.

Ini, TOML

```
[execution_nodes:vars]
# This tells the execution nodes which controllers to peer with for work
automation_controller_peers = ['ip-10-1-10-12.us-east-1.compute.internal', 'ip-10-1-20-15.us-east-1.compute.internal', 'ip-10-1-30-18.us-east-1.compute.internal']

# This tells the execution nodes to add themselves to the 'default' instance group
automation_controller_registry_groups = ['default']
```

By defining these sections, your `inventory` file instructs the installer to:

1. **Skip** local database installation.
    
2. **Connect** all controller nodes to your external **Amazon RDS** instance.
    
3. **Configure** the controller cluster to sit behind your **ALB's DNS name**.
    
4. **Link** your execution nodes to the controller cluster.