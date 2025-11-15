Here are the steps for running the `setup.sh` installer script, incorporating the best practice for securely handling your database password.

The general workflow is:

1. **Secure** your database password using Ansible Vault.
    
2. **Run** the installer script from the correct directory.
    
3. **Provide** the vault password at the prompt to unlock the database password.
    

---

### Step 1: Secure Your Database Password (Best Practice)

**Do not** put your clear-text RDS password in the `inventory` file. Instead, use `ansible-vault` to encrypt it.

1. **Find `ansible-vault`:** The `ansible-vault` command-line tool is included in the Ansible installation.
    
2. **Encrypt Your Password:** On your control node (or any machine with Ansible installed), run the following command. Replace `YOUR_SUPER_SECRET_PASSWORD` with your actual RDS password.
    
    Bash
    
    ```
    ansible-vault encrypt_string --stdin-name 'pg_password'
    ```
    
3. **Provide the Passwords:**
    
    - It will first prompt you for `YOUR_SUPER_SECRET_PASSWORD` (your RDS password). Type or paste it and press `Enter`.
        
    - It will then ask for a **New Vault Password**. This is a _new_ password you are creating to _protect_ your RDS password. Enter a strong, memorable password.
        
    - It will ask you to **Confirm New Vault Password**. Re-enter it.
        
4. **Copy the Output:** The command will output a block of text that looks like this:
    
    YAML
    
    ```
    pg_password: !vault |
          $ANSIBLE_VAULT;1.1;AES265
          363836643132623336333934336233316262316132623432363738323235313162313635393036
          3664653230623132653331393661663730313330623363390a3662366231336430336231336437
          613437346166343530363231306161353139363063346430393038653635336633633130323336
          35373336643038313430320a
    ```
    
5. **Paste in `inventory` File:** Open your `inventory` file. **Delete** the line `pg_password='YOUR_SUPER_SECRET_PASSWORD'` and **paste** this entire `!vault` block in its place. The `[all:vars]` section should now look something like this:
    
    Ini, TOML
    
    ```
    [all:vars]
    
    pg_host='aap-db.c1k2x3y4z5.us-east-1.rds.amazonaws.com'
    pg_port='5432'
    pg_database='aapdb'
    pg_username='aap_admin'
    pg_sslmode='prefer'
    
    # Your new encrypted password block
    pg_password: !vault |
          $ANSIBLE_VAULT;1.1;AES265
          363836643132623336333934336233336262316132623432363738323235313162313635393036
          3664653230623132653331393661663730313330623363390a3662366231336430336231336437
          613437346166343530363231306161353139363063346430393038653635336633633130323336
          35373336643038313430320a
    
    automation_controller_host='ansible.yourdomain.com'
    ```
    

---

### Step 2: Run the Installer Script

You must run the installer from the directory that contains both the `setup.sh` script and the `inventory` file you just edited.

1. **Navigate to Installer Directory:**
    
    - Download the AAP installer bundle from Red Hat and unpack it.
        
    - `cd` into the installer directory:
        
    
    Bash
    
    ```
    # Example:
    # tar -xvf ansible-automation-platform-setup-bundle-latest.tar.gz
    cd ansible-automation-platform-setup-bundle-2.4-1
    ```
    
2. **Run the Installer:**
    
    - You must run the script with `sudo` or as the `root` user.
        
    - Use the **`--ask-vault-pass`** flag. This tells the installer to prompt you for the "New Vault Password" you created in Step 1.
        
    
    Bash
    
    ```
    sudo ./setup.sh --ask-vault-pass
    ```
    
3. **Enter Your Vault Password:**
    
    - The script will start, and the first thing it will do is prompt you for the vault password:
        
    
    ```
    Vault password:
    ```
    
    - Type the **Vault Password** (not your RDS password) that you created in Step 1.
        

The installer will now use this password to decrypt the `pg_password` block in your `inventory` file and proceed with the installation, securely connecting to your Amazon RDS instance.

> **Note:** The `setup.sh` script is designed to find the `inventory` file in its own directory by default. You do not need to specify an `-i inventory` flag as you would with a normal `ansible-playbook` command.