# Ansible Dynamic Assignments and Community Roles Implementation

## Project Overview
This project demonstrates the implementation of Ansible dynamic assignments and community roles for managing multi-environment infrastructure. The configuration includes dynamic variable loading, community role integration (MySQL, Nginx, Apache), and environment-specific configurations.

## Repository Structure
- **GitHub Repository**: [https://github.com/Munyat/ansible-config-mgt](https://github.com/Munyat/ansible-config-mgt)
- **Branch**: `dynamic-assignments`

## Key Implementation Files with Direct Links

### 1. **Ansible Configuration**
- **File**: [`ansible.cfg`](https://github.com/Munyat/ansible-config-mgt/blob/main/ansible.cfg)
- **Purpose**: Global Ansible configuration settings

### 2. **Dynamic Assignments Configuration**
- **File**: [`dynamic-assignments/env-vars.yml`](https://github.com/Munyat/ansible-config-mgt/blob/main/dynamic-assignments/env-vars.yml)
- **Purpose**: Dynamically loads environment-specific variables using `include_vars`
- **Screenshot**: ![env-vars.yml](screenshots/02-dynamic-assignments-env-vars-yml.png)

### 3. **Environment Variables**
- **dev.yml**: [`env-vars/dev.yml`](https://github.com/Munyat/ansible-config-mgt/blob/main/env-vars/dev.yml)
- **uat.yml**: [`env-vars/uat.yml`](https://github.com/Munyat/ansible-config-mgt/blob/main/env-vars/uat.yml)
- **stage.yml**: [`env-vars/stage.yml`](https://github.com/Munyat/ansible-config-mgt/blob/main/env-vars/stage.yml)
- **prod.yml**: [`env-vars/prod.yml`](https://github.com/Munyat/ansible-config-mgt/blob/main/env-vars/prod.yml)

### 4. **Inventory Files**
- **dev.ini**: [`inventory/dev.ini`](https://github.com/Munyat/ansible-config-mgt/blob/main/inventory/dev.ini)
- **uat.ini**: [`inventory/uat.ini`](https://github.com/Munyat/ansible-config-mgt/blob/main/inventory/uat.ini)
- **stage.ini**: [`inventory/staging.ini`](https://github.com/Munyat/ansible-config-mgt/blob/main/inventory/staging.ini)
- **prod.ini**: [`inventory/prod.ini`](https://github.com/Munyat/ansible-config-mgt/blob/main/inventory/prod.ini)

### 5. **Playbooks**
- **Main Playbook**: [`playbooks/site.yml`](https://github.com/Munyat/ansible-config-mgt/blob/main/playbooks/site.yml)
- **Purpose**: Orchestrates playbook execution with dynamic includes
- **Screenshot**: ![site.yml dynamic include](screenshots/03-site-yml-dynamic-include.png)

- **Common Playbook**: [`playbooks/common.yml`](https://github.com/Munyat/ansible-config-mgt/blob/main/playbooks/common.yml)
- **Purpose**: Common tasks for all servers

### 6. **Static Assignments**
- **Load Balancers**: [`static-assignments/loadbalancers.yml`](https://github.com/Munyat/ansible-config-mgt/blob/main/static-assignments/loadbalancers.yml)
- **Purpose**: Configures conditional load balancer roles (Nginx/Apache)
- **Screenshot**: ![loadbalancers.yml](screenshots/12-loadbalancers-yml.png)

- **Common Tasks**: [`static-assignments/common.yml`](https://github.com/Munyat/ansible-config-mgt/blob/main/static-assignments/common.yml)
- **Web Servers**: [`static-assignments/webservers.yml`](https://github.com/Munyat/ansible-config-mgt/blob/main/static-assignments/webservers.yml)
- **UAT Web Servers**: [`static-assignments/uat-webservers.yml`](https://github.com/Munyat/ansible-config-mgt/blob/main/static-assignments/uat-webservers.yml)

### 7. **Community Roles**

#### **Apache Role**
- **Defaults**: [`roles/apache/defaults/main.yml`](https://github.com/Munyat/ansible-config-mgt/blob/main/roles/apache/defaults/main.yml)
- **Load Balancer Config**: [`roles/apache/loadbalancers.yml`](https://github.com/Munyat/ansible-config-mgt/blob/main/roles/apache/loadbalancers.yml)

#### **MySQL Role**
- **Defaults**: [`roles/mysql/defaults/main.yml`](https://github.com/Munyat/ansible-config-mgt/blob/main/roles/mysql/defaults/main.yml)
- **Tasks**: [`roles/mysql/tasks/main.yml`](https://github.com/Munyat/ansible-config-mgt/blob/main/roles/mysql/tasks/main.yml)

#### **Nginx Role**
- **Defaults**: [`roles/nginx/defaults/main.yml`](https://github.com/Munyat/ansible-config-mgt/blob/main/roles/nginx/defaults/main.yml)
- **Purpose**: Default variables for Nginx load balancer role
- **Screenshot**: ![nginx variables](screenshots/10-nginx-variables.png)

#### **Custom Web Server Role**
- **Defaults**: [`roles/webserver/defaults/main.yml`](https://github.com/Munyat/ansible-config-mgt/blob/main/roles/webserver/defaults/main.yml)
- **Tasks**: [`roles/webserver/tasks/main.yml`](https://github.com/Munyat/ansible-config-mgt/blob/main/roles/webserver/tasks/main.yml)

## Implementation Steps

### Step 1: Git Setup and Branch Creation
```bash
git init
git pull https://github.com/Munyat/ansible-config-mgt.git
git branch roles-feature
git switch roles-feature
```
![Git init and pull](screenshots/05-git-init-pull-command.png)

### Step 2: Community Roles Installation
- MySQL role: `ansible-galaxy install geerlingguy.mysql`
- Nginx role: `ansible-galaxy install geerlingguy.nginx`
- Apache role: `ansible-galaxy install geerlingguy.apache`

### Step 3: Role Configuration
- Modified role variables for environment-specific configurations
- Configured conditional logic for load balancer selection
- Set up dynamic variable loading per environment

### Step 4: Git Changes and Commit
![Git status roles changes](screenshots/07-git-status-roles-changes.png)

### Step 5: Nginx Configuration Example
![Nginx config](screenshots/nginx%20config.png)

### Step 6: Testing
![Test execution](screenshots/test.png)

### Step 7: Updated Site.yml with Load Balancer Import
- **File**: [`playbooks/site.yml`](https://github.com/Munyat/ansible-config-mgt/blob/main/playbooks/site.yml) (updated)
- **Purpose**: Includes load balancer assignment with conditional logic
- **Screenshot**: ![site.yml lb import](screenshots/13-site-yml-lb-import.png)

## Key Features Implemented

### 1. **Dynamic Variable Assignment**
- Environment-specific variables loaded at runtime
- Uses `include_vars` with `with_first_found` loop
- Supports multiple environments: dev, stage, uat, prod

### 2. **Community Role Integration**
- **MySQL Role**: Database installation and configuration
- **Nginx Role**: Load balancer setup with upstream configuration
- **Apache Role**: Alternative load balancer option

### 3. **Conditional Load Balancer Selection**
```yaml
- { role: nginx, when: enable_nginx_lb and load_balancer_is_required }
- { role: apache, when: enable_apache_lb and load_balancer_is_required }
```

### 4. **Environment-Specific Configuration**
- UAT environment configured with Nginx load balancer
- Variables defined in `env-vars/uat.yml`
- Switch between Nginx and Apache by changing boolean flags

### 5. **Complete Directory Structure**
```
ansible-config-mgt/
├── ansible.cfg
├── dynamic-assignments/
│   └── env-vars.yml
├── env-vars/
│   ├── dev.yml
│   ├── prod.yml
│   ├── stage.yml
│   └── uat.yml
├── inventory/
│   ├── dev.ini
│   ├── prod.ini
│   ├── staging.ini
│   ├── test-inventory.ini
│   └── uat.ini
├── playbooks/
│   ├── common.yml
│   └── site.yml
├── roles/
│   ├── apache/
│   ├── mysql/
│   ├── nginx/
│   └── webserver/
└── static-assignments/
    ├── common.yml
    ├── loadbalancers.yml
    └── webservers.yml
```

## Usage Examples

### Run Playbook for UAT Environment:
```bash
ansible-playbook -i inventory/uat.ini playbooks/site.yml
```

### Test Specific Component:
```bash
ansible-playbook -i inventory/uat.ini playbooks/site.yml --tags="loadbalancer"
```

### Dry Run (Check Mode):
```bash
ansible-playbook -i inventory/uat.ini playbooks/site.yml --check
```

## References
- [Ansible Documentation](https://docs.ansible.com/)
- [Ansible Galaxy](https://galaxy.ansible.com/)
- [geerlingguy.mysql Role](https://galaxy.ansible.com/geerlingguy/mysql)
- [geerlingguy.nginx Role](https://github.com/Munyat/ansible-config-mgt/blob/main/roles/nginx/README.md)
- [geerlingguy.apache Role](https://github.com/Munyat/ansible-config-mgt/blob/main/roles/apache/README.md)