# Deploy Spring Petclinic Using Ansible

## Objective

The objective of this task is to automate the deployment of the Spring Petclinic application using Ansible.

This Ansible setup performs the following tasks:

* Creates an inventory containing target host information
* Installs required software on the remote server
* Installs Docker
* Logs in to Nexus Docker Registry
* Pulls the Spring Petclinic Docker image from Nexus
* Stops and removes any existing Spring Petclinic container
* Deploys the new Spring Petclinic container
* Verifies that the application is running
* Checks the application in a web browser

---

## Prerequisites

Before starting this task, make sure the following software and services are installed and configured:

* Docker Desktop
* Ansible
* SSH
* Nexus Repository Manager
* Spring Petclinic Docker image pushed to Nexus
* Ubuntu-based remote host or Ubuntu Docker container with SSH enabled

In this setup, the remote host is an Ubuntu Docker container, and SSH is exposed on port `2222`.

---

## Project Structure

```text
spring-petclinic-ansible/
│
├── inventory
├── deploy.yml
├── ansible.cfg
├── vars.yml
└── vault.yml
```

---

## Step 1: Create Inventory File

Create an `inventory` file inside the project directory.

```ini
[app_servers]
petclinic-server

[app_servers:vars]
ansible_host=localhost
ansible_port=2222
ansible_user=ansible
ansible_password=ansible
ansible_become_password=ansible
ansible_connection=ssh
ansible_python_interpreter=/usr/bin/python3
```

Here, `petclinic-server` represents the target server where the Spring Petclinic application will be deployed.

Since the remote host is running as an Ubuntu Docker container, SSH is exposed on port `2222`.

---

## Step 2: Verify Ansible Connectivity

Run the following command to verify that Ansible can connect to the target server:

```bash
ansible app_servers -i inventory -m ping
```

Expected successful output:

```text
petclinic-server | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
```

---

## Step 3: Create Variables File

Create a `vars.yml` file to store the Nexus registry and Docker image details.

```yaml
nexus_registry: "localhost:8082"
nexus_username: "admin"
nexus_password: "your-nexus-password"
docker_image: "localhost:8082/spring-petclinic:latest"
```

Replace the values according to your Nexus configuration.

Example:

```yaml
nexus_registry: "nexus.example.com:8082"
nexus_username: "admin"
nexus_password: "admin123"
docker_image: "nexus.example.com:8082/spring-petclinic:1.0.0"
```

---

## Step 4: Create Ansible Configuration File

Create an `ansible.cfg` file.

```ini
[defaults]
inventory = inventory
host_key_checking = False
retry_files_enabled = False
```

This configuration disables SSH host key checking and sets the default inventory file.

---

## Step 5: Create Deployment Playbook

Create a `deploy.yml` file.

```yaml
---
- name: Deploy Spring Petclinic Application
  hosts: app_servers
  become: true

  vars_files:
    - vars.yml

  tasks:

    - name: Install Docker
      apt:
        name: docker.io
        state: present
        update_cache: yes

    - name: Login to Nexus Docker Registry
      shell: |
        echo "{{ nexus_password }}" | docker login {{ nexus_registry }} \
        -u "{{ nexus_username }}" \
        --password-stdin

    - name: Pull Spring Petclinic Image
      shell: |
        docker pull {{ docker_image }}

    - name: Stop existing Spring Petclinic container
      shell: |
        docker stop spring-petclinic || true
        docker rm spring-petclinic || true

    - name: Run Spring Petclinic Container
      shell: |
        docker run -d \
          --name spring-petclinic \
          -p 8080:8080 \
          {{ docker_image }}

    - name: Verify container is running
      shell: docker ps
      register: docker_output

    - name: Show running containers
      debug:
        var: docker_output.stdout_lines
```

---

## Step 6: Execute the Playbook

Run the following command from the project directory:

```bash
ansible-playbook -i inventory deploy.yml
```

If everything is configured correctly, the playbook should complete successfully.

Expected output:

```text
PLAY RECAP *********************************************************************

petclinic-server          : ok=8    changed=5    unreachable=0    failed=0
```

---

## Step 7: Verify Docker Image on Remote Server

SSH into the remote server:

```bash
ssh ansible@localhost -p 2222
```

Check whether the Docker image was pulled successfully:

```bash
docker images
```

You should see the Spring Petclinic image pulled from Nexus.

Example:

```text
REPOSITORY                          TAG       IMAGE ID       CREATED        SIZE
localhost:8082/spring-petclinic     latest    xxxxxxxxxxxx   2 days ago     300MB
```

---

## Step 8: Verify Running Container

Run the following command on the remote server:

```bash
docker ps
```

Expected output:

```text
CONTAINER ID   IMAGE                                PORTS                    NAMES
xxxxxxxxxxxx   localhost:8082/spring-petclinic      0.0.0.0:8080->8080/tcp   spring-petclinic
```

This confirms that the Spring Petclinic container is running successfully.

---

## Step 9: Verify Application in Browser

Open the following URL in a web browser:

```text
http://localhost:8080
```

The Spring Petclinic homepage should be displayed.

If the application page opens successfully, the deployment is complete.

---

## Optional: Using Ansible Vault

For better security, sensitive values like Nexus username and password can be stored in `vault.yml`.

Create encrypted vault file:

```bash
ansible-vault create vault.yml
```

Example content:

```yaml
nexus_username: "admin"
nexus_password: "your-nexus-password"
```

Then update `deploy.yml`:

```yaml
vars_files:
  - vars.yml
  - vault.yml
```

Run the playbook with vault password prompt:

```bash
ansible-playbook -i inventory deploy.yml --ask-vault-pass
```

---

## Final Result

After completing this task:

* Ansible inventory is created
* Target server connectivity is verified
* Docker is installed on the remote server
* Spring Petclinic Docker image is pulled from Nexus
* Existing container is removed
* New Spring Petclinic container is deployed
* Application is verified in the browser

The Spring Petclinic application is now successfully deployed using Ansible.
