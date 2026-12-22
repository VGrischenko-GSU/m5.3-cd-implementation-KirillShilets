# Homework 5.3: Ansible Configuration Management (Required) + CD Implementation for Mock Project (Optional)

**Aligned with:** Module 5.3 - CD

## Overview

This assignment has two parts:

- **Part 1 — Required for everyone:** Implement configuration management using Ansible to automate nginx installation and configuration with dynamic content generation on a **VirtualBox VM discovered through Ansible's VirtualBox dynamic inventory plugin**. This is the core Ansible skills exercise for this module — dynamic inventory, modules, Jinja2 templates, and handlers — and every student must complete it.
- **Part 2 — Optional / bonus:** Implement a complete Continuous Delivery setup for the mock e-commerce application (RealWorld Conduit) using **three dedicated VirtualBox VMs** — one each for the database, the backend, and the frontend — all running their service **natively, with no Docker involved**. Deployment of the backend and frontend is automated through **two separate, independently parametrized Jenkins pipelines**, each letting you pick the exact artifact version to deploy straight from Nexus. Database provisioning is **deliberately kept out of Jenkins** — it is a one-time infrastructure step you run by hand with Ansible. This part is **not required to pass** this homework, but it demonstrates production-grade CD skills and is graded as bonus credit on top of the required part.

## Prerequisites

### Required for Part 1
- [ ] Completed Module 5.3 presentations (CD fundamentals, Ansible, Jenkins pipelines)
- [ ] VirtualBox installed on your workstation, with capacity for one more VM (1 vCPU / 1 GB RAM / 10 GB disk is enough for this task)
- [ ] VirtualBox Guest Additions ISO available (needed so the VM reports its IP address as a guest property, which the dynamic inventory plugin reads)
- [ ] Ansible installed **on the same machine where VirtualBox itself is installed** — the `community.general.virtualbox` inventory plugin shells out to the local `VBoxManage` command, so it cannot run from a remote control node
- [ ] `community.general` Ansible collection installed (provides the `virtualbox` inventory plugin)
- [ ] Understanding of Ansible playbooks and modules
- [ ] Basic understanding of nginx configuration
- [ ] Git repository access
- [ ] OpenWeatherMap API key (free tier available)

### Additional prerequisites for the optional Part 2
- [ ] Completed Homework 5.1: CI Environment Configuration (`jenkins-vm`, `sonarqube-vm`, `nexus-vm` running on the VirtualBox host-only network `192.168.56.0/24`, Nexus `maven-releases`/`maven-snapshots` and `raw-releases`/`raw-snapshots` repositories created)
- [ ] Completed Homework 5.2: CI Pipeline Implementation (Jenkins pipelines building the frontend and backend, running tests, and uploading the backend JAR to the Nexus Maven repository and the frontend build archive to the Nexus Raw repository)
- [ ] VirtualBox installed, with enough free resources for **three** more VMs alongside the three existing CI VMs
- [ ] Ansible installed on a control node that can reach all application VMs over the `192.168.56.0/24` host-only network — either `jenkins-vm` itself (recommended for the backend/frontend pipelines) or your workstation (required for the one-time database provisioning, which must never run from Jenkins)
- [ ] SSH client and the ability to generate **separate** SSH key pairs for Ansible — one pair used by Jenkins (backend/frontend VMs only) and one pair kept only on your workstation (database VM)
- [ ] Understanding of Ansible roles, variables, handlers, and Ansible Vault
- [ ] `community.mysql` Ansible collection (for native MySQL database/user management) and `community.general` collection (for the `maven_artifact` module) installed on the control node(s)
- [ ] Nexus Maven and Raw repository URLs and credentials documented (from Homework 5.1, Subtask 6.2)
- [ ] Familiarity with the Active Choices Jenkins plugin (`uno-choice`), already used for dynamic branch selection in Homework 5.2

## Learning Objectives

### Required (Part 1)
By completing Part 1, you will:
1. Create Ansible playbooks for infrastructure automation
2. Use Ansible dynamic inventory with VirtualBox (the `community.general.virtualbox` plugin)
3. Use Ansible modules (`uri`, `template`) for dynamic content generation
4. Implement Jinja2 templates for configuration management
5. Create and configure handlers for service management

### Optional (Part 2)
By completing Part 2, you will additionally:
6. Provision three dedicated VirtualBox VMs — one per tier (database, backend, frontend) — as isolated Continuous Delivery targets
7. Design a static Ansible inventory with per-tier groups, separate variable files, and separate Ansible Vault files per tier
8. Deploy a Java backend as a native `systemd`-managed service and a frontend as static files served by host-installed nginx — all without Docker — each on its own VM
9. Deliberately keep database provisioning **outside** of Jenkins/CD, running it as a manual, one-time Ansible playbook instead
10. Fetch versioned build artifacts from Nexus Maven and Raw repositories using the `community.general.maven_artifact` and `get_url` modules
11. Build **two separate, independently parametrized** Jenkins Continuous Delivery pipelines — one for the backend, one for the frontend
12. Use the Active Choices Jenkins plugin to query Nexus for available artifact versions and expose them as a selectable dropdown parameter
13. Chain each CD pipeline so it triggers automatically after its corresponding CI pipeline (Homework 5.2) publishes a new artifact

---

## Task 1: Ansible Playbook for Nginx Configuration (Required)

**Objective:** Create an Ansible playbook to install and configure nginx with dynamic weather information display, targeting a VirtualBox VM discovered through Ansible's VirtualBox dynamic inventory plugin

### Subtask 1.1: Prepare Infrastructure

**Goal:** Set up a VirtualBox VM and obtain API credentials

**Task Description:**
- Create a new VirtualBox VM (e.g., named `nginx-weather-vm`):
  - OS: Ubuntu 22.04 LTS (or another supported Linux distribution)
  - 1 vCPU / 1 GB RAM / 10 GB disk is sufficient
  - **Adapter 1:** NAT (internet access for package installation and API calls)
  - **Adapter 2:** Host-only, static IP on your lab's host-only network (e.g., `192.168.56.13`, continuing the numbering from Homework 5.1 if you already have that network configured)
- Install the OS, create an administrative user, and enable the SSH server
- **Install VirtualBox Guest Additions** inside the VM — this is required so the VM publishes its IP address as a guest property that the dynamic inventory plugin can read
- Configure the VM's firewall (`ufw`) to allow HTTP (port 80) and SSH (port 22) from the host-only network
- Assign the VM to a **VirtualBox group** (e.g., `/nginx-weather`) via VirtualBox Manager or `VBoxManage modifyvm nginx-weather-vm --groups /nginx-weather` — this is the VirtualBox equivalent of an AWS tag, and is what the dynamic inventory will filter on
- Ensure the VM has internet connectivity for API calls
- Obtain an OpenWeatherMap API key from openweathermap.org
- Choose a city for weather information display
- Document the VM's name, VirtualBox group, host-only IP address, and SSH details
- Test SSH connectivity to the VM

**Acceptance Criteria:**
- [ ] VirtualBox VM created with NAT and host-only adapters
- [ ] VirtualBox Guest Additions installed and running inside the VM
- [ ] Firewall configured for HTTP and SSH access
- [ ] VM assigned to a VirtualBox group for dynamic inventory filtering
- [ ] VM accessible via SSH
- [ ] OpenWeatherMap API key obtained and documented
- [ ] City selected for weather information
- [ ] VM details documented

**Resources:**
- [VirtualBox User Manual](https://www.virtualbox.org/manual/UserManual.html)
- [VirtualBox Guest Additions](https://www.virtualbox.org/manual/ch04.html)
- [VirtualBox VM Groups](https://www.virtualbox.org/manual/ch01.html#gui-vmgroups)
- [OpenWeatherMap API Documentation](https://openweathermap.org/api)
- [OpenWeatherMap API Key Registration](https://openweathermap.org/appid)

### Subtask 1.2: Configure Ansible Dynamic Inventory

**Goal:** Set up Ansible with the VirtualBox dynamic inventory plugin

**Task Description:**
- Install the `community.general` collection (`ansible-galaxy collection install community.general`), which provides the `virtualbox` inventory plugin
- Verify the `VBoxManage` CLI is available and working from the machine where Ansible runs (this must be your VirtualBox host machine)
- Create a dynamic inventory configuration file for VirtualBox (e.g., `vbox.yml`):
  - `plugin: community.general.virtualbox`
  - Configure settings to compose the `ansible_host` variable from the VM's guest-reported IP address
  - Configure filters/groups so only VMs in the `/nginx-weather` VirtualBox group (or matching a name pattern) are included
  - Configure `compose` to set `ansible_user` and `ansible_ssh_private_key_file` if needed
- Test dynamic inventory discovery using `ansible-inventory -i vbox.yml --list`
- Verify the correct VM is discovered, with its IP address resolved from the guest property
- Verify filtering by VirtualBox group works correctly (only the intended VM(s) appear)
- Configure `ansible.cfg` to use this dynamic inventory file by default
- Test Ansible connectivity to the discovered host using the `ping` module

**Acceptance Criteria:**
- [ ] `community.general` collection installed (provides the `virtualbox` inventory plugin)
- [ ] `VBoxManage` CLI confirmed working from the Ansible control node
- [ ] Dynamic inventory configuration file (`vbox.yml`) created
- [ ] Inventory plugin configured with appropriate group filtering
- [ ] VM discovered correctly using dynamic inventory, with the correct IP address
- [ ] Group-based filtering working
- [ ] Ansible connectivity test successful to the discovered host
- [ ] `ansible.cfg` configured to use the dynamic inventory file

**Resources:**
- [Ansible Installation Guide](https://docs.ansible.com/ansible/latest/installation_guide/index.html)
- [`community.general.virtualbox` Inventory Plugin](https://docs.ansible.com/ansible/latest/collections/community/general/virtualbox_inventory.html)
- [Ansible Dynamic Inventory](https://docs.ansible.com/ansible/latest/user_guide/intro_dynamic_inventory.html)
- [VirtualBox Guest Properties](https://www.virtualbox.org/manual/ch09.html#guestadd-guestprops)

### Subtask 1.3: Install and Configure Nginx

**Goal:** Automate nginx installation and basic configuration

**Task Description:**
- Create Ansible playbook file for nginx installation and configuration
- Configure playbook to target hosts discovered by the VirtualBox dynamic inventory
- Add playbook task to install nginx package (using `apt` for Ubuntu/Debian)
- Configure nginx to start on boot and ensure service is running
- Create nginx configuration for serving HTML content
- Set up appropriate document root directory (e.g., `/var/www/html`)
- Configure nginx to listen on port 80
- Ensure proper file permissions for nginx directories
- Test nginx installation and basic functionality using dynamic inventory

**Acceptance Criteria:**
- [ ] Playbook file created
- [ ] Playbook configured to use the VirtualBox dynamic inventory
- [ ] Nginx installation task added to playbook
- [ ] Nginx service configured to start on boot
- [ ] Nginx service running
- [ ] Basic nginx configuration created
- [ ] Document root directory configured with proper permissions
- [ ] Nginx accessible via HTTP
- [ ] Playbook executes successfully using dynamic inventory

**Resources:**
- [Ansible Package Management Modules](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/package_module.html)
- [Ansible Service Module](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/service_module.html)
- [Nginx Configuration Guide](https://nginx.org/en/docs/)
- [Ansible Playbook Execution](https://docs.ansible.com/ansible/latest/user_guide/playbooks.html)

### Subtask 1.4: Implement Weather API Integration

**Goal:** Fetch weather data using Ansible uri module

**Task Description:**
- Use Ansible uri module to fetch weather data from OpenWeatherMap API
- Configure API endpoint with city name and API key
- Use OpenWeatherMap Current Weather Data API endpoint
- Store API response in a variable for template processing
- Handle API response parsing (JSON format)
- Extract relevant weather data (temperature, description, humidity, etc.)
- Add error handling for API failures (network issues, invalid API key, etc.)
- Configure API key securely (use Ansible Vault or environment variables)
- Test API integration and verify data retrieval
- Verify API response structure and data availability

**Acceptance Criteria:**
- [ ] Uri module configured to call OpenWeatherMap API
- [ ] API endpoint correctly configured with city and API key
- [ ] API key properly secured (Ansible Vault or environment variables)
- [ ] API response successfully retrieved
- [ ] Response data stored in variable
- [ ] JSON parsing working correctly
- [ ] Error handling implemented
- [ ] API integration tested and working

**Resources:**
- [Ansible Uri Module](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/uri_module.html)
- [OpenWeatherMap Current Weather API](https://openweathermap.org/current)
- [Ansible Vault for Secrets](https://docs.ansible.com/ansible/latest/user_guide/vault.html)
- [Ansible Variables](https://docs.ansible.com/ansible/latest/user_guide/playbooks_variables.html)

### Subtask 1.5: Create Jinja2 Template for HTML Page

**Goal:** Generate HTML page with weather information using Jinja2 templates

**Task Description:**
- Create Jinja2 template file for HTML page (e.g., `weather.html.j2`)
- Design HTML structure with weather information display
- Use template variables to inject weather data from API response
- Format weather information:
  - Temperature (convert from Kelvin to Celsius if needed)
  - Weather description
  - Humidity
  - Wind speed
  - City name
- Add styling for better presentation (CSS)
- Include timestamp showing when data was fetched
- Make the page responsive and visually appealing
- Use Ansible template module to generate HTML file from template
- Deploy HTML file to nginx document root directory

**Acceptance Criteria:**
- [ ] Jinja2 template file created
- [ ] HTML structure designed with weather information
- [ ] Template variables properly configured
- [ ] Weather data displayed correctly (temperature, description, humidity, etc.)
- [ ] Styling applied to HTML page
- [ ] Timestamp displayed on page
- [ ] Template module used to generate HTML file
- [ ] HTML file created in nginx document root
- [ ] HTML page displays correctly in web browser

**Resources:**
- [Ansible Template Module](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/template_module.html)
- [Jinja2 Template Designer Documentation](https://jinja.palletsprojects.com/en/3.1.x/templates/)
- [Ansible Templates](https://docs.ansible.com/ansible/latest/user_guide/playbooks_templating.html)

### Subtask 1.6: Create Handler for Nginx Restart

**Goal:** Implement handler to restart nginx when content changes

**Task Description:**
- Create handler section in playbook
- Define handler task to restart nginx service
- Use Ansible service module for nginx restart
- Configure template task to notify handler when HTML file is updated
- Ensure handler triggers only when content actually changes (idempotent behavior)
- Test handler execution after template updates
- Verify nginx restarts correctly after content changes
- Test that handler does not trigger when content is unchanged

**Acceptance Criteria:**
- [ ] Handler section created in playbook
- [ ] Handler task defined to restart nginx
- [ ] Template task configured with notify directive
- [ ] Handler triggers when content changes
- [ ] Handler does not trigger when content unchanged (idempotent)
- [ ] Nginx restart verified after handler execution
- [ ] Handler behavior tested and working correctly

**Resources:**
- [Ansible Handlers](https://docs.ansible.com/ansible/latest/user_guide/playbooks_handlers.html)
- [Ansible Handlers Best Practices](https://docs.ansible.com/ansible/latest/user_guide/playbooks_best_practices.html#handlers)

### Subtask 1.7: Test and Verify Complete Playbook

**Goal:** Execute complete playbook and verify functionality

**Task Description:**
- Run complete Ansible playbook using the VirtualBox dynamic inventory
- Verify nginx installation and service status
- Check HTML page is accessible via web browser using the VM's host-only IP
- Verify weather information is displayed correctly on the page
- Test idempotency by running playbook multiple times
- Verify handler behavior on subsequent runs
- Test dynamic inventory by verifying VM discovery through the VirtualBox group filter
- Test the playbook with an additional VirtualBox VM in the same group, if you create one
- Verify the playbook works correctly with dynamically discovered hosts
- Document playbook execution and results
- Capture screenshots of successful execution and the web page

**Acceptance Criteria:**
- [ ] Playbook executes successfully using dynamic inventory
- [ ] Nginx installed and running
- [ ] HTML page accessible via HTTP using the VM's host-only IP
- [ ] Weather information displayed correctly
- [ ] Playbook is idempotent (no changes on second run)
- [ ] Handler works correctly
- [ ] Dynamic inventory discovery working
- [ ] Playbook works with dynamically discovered hosts
- [ ] Documentation created
- [ ] Screenshots provided

**Resources:**
- [Ansible Playbook Execution](https://docs.ansible.com/ansible/latest/user_guide/playbooks.html)
- [Ansible Playbook Best Practices](https://docs.ansible.com/ansible/latest/user_guide/playbooks_best_practices.html)
- [Ansible Dynamic Inventory Best Practices](https://docs.ansible.com/ansible/latest/user_guide/intro_dynamic_inventory.html)

---

# Optional / Bonus Track: CD Implementation for Mock Project

> **Everything below this point (Tasks 2-11) is optional.** It is not required to pass this homework — Task 1 above is the mandatory deliverable for everyone. Completing this track demonstrates production-grade Continuous Delivery skills using Ansible and Jenkins together, and is graded as **bonus credit on top of** the required Task 1 grade (see the Grading Criteria section). It assumes Homeworks 5.1 and 5.2 are already completed (VirtualBox CI environment + a Nexus repository containing versioned backend/frontend artifacts).

Implement continuous delivery for the mock e-commerce application (RealWorld Conduit) across **three dedicated VirtualBox VMs**, one per tier:

| VM | Host-only IP | Runs | Managed by |
|---|---|---|---|
| `db-vm` | `192.168.56.20` | Native MySQL Server | **Manual Ansible run only — never Jenkins** |
| `backend-vm` | `192.168.56.21` | Spring Boot JAR as a `systemd` service | Jenkins **backend-cd** pipeline |
| `frontend-vm` | `192.168.56.22` | Static React build served by nginx, reverse-proxying to `backend-vm` | Jenkins **frontend-cd** pipeline |

**None of the three application components run in Docker at any deployment target.** Each tier gets its own VM, its own Ansible role, and — for the two tiers that actually get redeployed on every release — its own independent, parametrized Jenkins pipeline:

- The **database** (`db-vm`) is provisioned and configured by running an Ansible playbook **directly from your own workstation, by hand**. It is intentionally excluded from any Jenkins job: schema and credential changes should never be an incidental side effect of a routine application deployment, and keeping the database playbook out of CD also means Jenkins never needs database credentials or SSH access to `db-vm` at all.
- The **backend** (`backend-vm`) is redeployed by the **`backend-cd`** Jenkins pipeline, which lets you pick the exact backend version to deploy from a dropdown populated live from Nexus.
- The **frontend** (`frontend-vm`) is redeployed by the **`frontend-cd`** Jenkins pipeline, independently of the backend, with the same kind of Nexus version dropdown.

## Project Context (Optional Track)

This optional track is the direct continuation of Homeworks 5.1 and 5.2:
- **Existing CI infrastructure**: `jenkins-vm` (`192.168.56.10`), `sonarqube-vm` (`192.168.56.11`), `nexus-vm` (`192.168.56.12`) on the `192.168.56.0/24` host-only network
- **Existing CI pipelines**: Jenkins pipelines build, test, and scan the frontend and backend, then publish the backend JAR to the Nexus Maven repository and the frontend build archive to the Nexus Raw repository, each versioned (e.g., `backend-1.0.0.jar`, `frontend-1.0.0.zip`)
- **Missing piece (this optional track)**: nothing deploys those artifacts anywhere yet. You will add three new VMs, Ansible roles/playbooks to deploy MySQL (manually), the backend, and the frontend as native services, and two independent Jenkins CD pipelines — one per deployable tier — that each let you choose the artifact version to roll out.

```
CI (Homework 5.2)
┌───────────────────────┐   publish artifact   ┌───────────────────┐
│ Jenkins CI pipelines   │ ─────────────────────►│  nexus-vm          │
│ (backend + frontend)   │                       │  Maven/Raw repos   │
└───────────┬────────────┘                       │  (192.168.56.12)   │
            │ triggers (per component, on success)└─────────┬─────────┘
   ┌────────┴─────────┐                            fetch artifact ▲  ▲ (version chosen in the pipeline)
   ▼                  ▼                                           │  │
┌─────────────────┐ ┌──────────────────┐                          │  │
│ Jenkins          │ │ Jenkins           │                          │  │
│ backend-cd       │ │ frontend-cd       │──────────────────────────┘  │
│ (choose version) │ │ (choose version)  │─────────────────────────────┘
└────────┬─────────┘ └─────────┬─────────┘
         │ ansible-playbook backend.yml      │ ansible-playbook frontend.yml
         ▼                                   ▼
┌──────────────────┐                 ┌───────────────────┐
│   backend-vm      │◄── proxy_pass ─│   frontend-vm       │
│  192.168.56.21     │   /api/* ───► │  192.168.56.22       │
│  systemd backend   │                │  nginx + static     │
└─────────┬──────────┘                └───────────────────┘
          │ DB_URL=192.168.56.20:3306
          ▼
┌──────────────────┐
│      db-vm         │  ← Provisioned MANUALLY: `ansible-playbook -i inventory/hosts.ini db.yml`
│  192.168.56.20      │     run directly by a human from their own workstation — never from Jenkins
│  native MySQL       │
└──────────────────┘
```

---

## Task 2: Provision the Application VMs (Optional)

**Objective:** Create three dedicated VirtualBox VMs — one for the database, one for the backend, one for the frontend — each isolated from the others

### Subtask 2.1: Create the Three VMs

**Goal:** Set up `db-vm`, `backend-vm`, and `frontend-vm` with the same conventions used for the CI VMs in Homework 5.1

**Task Description:**
- Create three new VirtualBox VMs:

| VM | OS | CPU | RAM | Disk | Host-only IP |
|---|---|---|---|---|---|
| `db-vm` | Ubuntu 22.04 LTS | 1 vCPU | 1 GB | 15 GB | `192.168.56.20` |
| `backend-vm` | Ubuntu 22.04 LTS | 2 vCPU | 2 GB | 15 GB | `192.168.56.21` |
| `frontend-vm` | Ubuntu 22.04 LTS | 1 vCPU | 1 GB | 10 GB | `192.168.56.22` |

- Each VM gets the same two-adapter layout used in Homework 5.1: **Adapter 1 — NAT** (package installation, artifact downloads) and **Adapter 2 — Host-only** with the static IP from the table above
- Install the OS, create an administrative user, enable the SSH server, and set each VM's hostname to match its role (`db-vm`, `backend-vm`, `frontend-vm`)
- Verify SSH connectivity to all three VMs from the host machine
- Record all three host-only IP addresses, hostnames, and SSH usernames

> **Note:** Creating all three VMs with a single `Vagrantfile` (multi-machine configuration) is strongly recommended — it makes the environment reproducible and documents each VM's resources and networking as code.

**Acceptance Criteria:**
- [ ] `db-vm`, `backend-vm`, and `frontend-vm` created with the resources specified above
- [ ] NAT and host-only adapters configured on all three; static IPs assigned as planned
- [ ] SSH connectivity verified to all three VMs
- [ ] Hostnames, IPs, and SSH usernames documented for all three

**Resources:**
- [VirtualBox User Manual](https://www.virtualbox.org/manual/UserManual.html)
- [VirtualBox Virtual Networking](https://www.virtualbox.org/manual/ch06.html)
- [Vagrant Multi-Machine Documentation](https://developer.hashicorp.com/vagrant/docs/multi-machine)

### Subtask 2.2: Prepare Each VM for Ansible Management

**Goal:** Make all three VMs reachable by Ansible, with credentials scoped correctly per tier

**Task Description:**
- Verify Python 3 is installed on all three VMs (required by Ansible's default `python3` interpreter)
- Generate **two separate** SSH key pairs for Ansible automation:
  - `ansible_cd_key` — used for `backend-vm` and `frontend-vm`; this key (or its private half) will later be uploaded to Jenkins, since Jenkins deploys to these two VMs
  - `ansible_db_key` — used only for `db-vm`; this key stays only on your workstation and is **never** uploaded to Jenkins, enforcing "no Jenkins access to the database VM" at the credentials level, not just procedurally
- Copy the appropriate public key to each VM's `~/.ssh/authorized_keys`
- Configure the host firewall (`ufw`) on each VM:
  - `db-vm`: allow `22/tcp` **only from your workstation's IP** (not from `jenkins-vm`), allow `3306/tcp` **only from `backend-vm`'s IP (`192.168.56.21`)** — no other source may reach MySQL at all
  - `backend-vm`: allow `22/tcp` from `jenkins-vm` and your workstation, allow `8080/tcp` from `frontend-vm`'s IP (`192.168.56.22`) and from the host machine (debugging)
  - `frontend-vm`: allow `22/tcp` from `jenkins-vm` and your workstation, allow `80/tcp` from the host-only network and from the host machine
  - Default inbound policy: deny; default outbound policy: allow, on all three VMs
- Test ad-hoc Ansible connectivity to each VM with its matching key: `ansible db -i inventory/hosts.ini -m ping --private-key ansible_db_key`, and similarly for `backend`/`frontend` with `ansible_cd_key`

**Acceptance Criteria:**
- [ ] Python 3 confirmed present on all three VMs
- [ ] Two separate SSH key pairs created, scoped exactly as described (DB key never leaves your workstation)
- [ ] Firewall rules configured per VM as specified; `db-vm` SSH is reachable only from your workstation, never from `jenkins-vm`
- [ ] MySQL port on `db-vm` reachable only from `backend-vm`'s specific IP
- [ ] Ansible `ping` succeeds against all three VMs using their respective keys

**Resources:**
- [Ansible Connection Guide (SSH)](https://docs.ansible.com/ansible/latest/user_guide/connection_details.html)
- [UFW Essentials](https://help.ubuntu.com/community/UFW)

### Subtask 2.3: Extend the Network Access Matrix

**Goal:** Document how all three VMs fit into the access matrix established in Homework 5.1

**Task Description:**
- Add the following rows to the access matrix documented in Homework 5.1:

| Source | Destination | Port | Purpose |
|---|---|---|---|
| Your workstation | `db-vm` | 22/TCP | **Manual** Ansible database provisioning (never from `jenkins-vm`) |
| `jenkins-vm` | `backend-vm` | 22/TCP | Ansible deploy via the `backend-cd` pipeline |
| `jenkins-vm` | `frontend-vm` | 22/TCP | Ansible deploy via the `frontend-cd` pipeline |
| `backend-vm` | `nexus-vm` | 8081/TCP | Download backend JAR from the Nexus Maven repository |
| `frontend-vm` | `nexus-vm` | 8081/TCP | Download frontend archive from the Nexus Raw repository |
| `backend-vm` | `db-vm` | 3306/TCP | Backend → MySQL connection |
| `frontend-vm` | `backend-vm` | 8080/TCP | Nginx reverse proxy → backend API |
| Host machine / browser | `frontend-vm` | 80/TCP | Access to the deployed frontend |
| Host machine / browser | `backend-vm` | 8080/TCP | Direct access to the backend API (debugging) |

- Explicitly confirm, and write down, that **`jenkins-vm` has no rule allowing access to `db-vm` on any port**
- Save the updated matrix in your documentation

**Acceptance Criteria:**
- [ ] Access matrix updated with all traffic flows across the three new VMs
- [ ] Confirmed and documented that `jenkins-vm` cannot reach `db-vm` on any port
- [ ] Confirmed and documented that MySQL on `db-vm` is reachable only from `backend-vm`'s specific IP

---

## Task 3: Ansible Project Structure and Inventory (Optional)

**Objective:** Lay out a role-based Ansible project with per-tier inventory groups and properly separated variables/secrets

### Subtask 3.1: Create the Ansible Project Skeleton

**Goal:** Set up the directory structure and base configuration files, with a clean separation between the database tier and the two CD-managed tiers

**Task Description:**
- Create the `ansible/` project directory with:
  - `ansible.cfg` — set the default inventory path, disable host key checking for the lab environment (or manage `known_hosts` properly)
  - `inventory/hosts.ini` — static inventory with **three** groups:
    ```ini
    [db]
    db-vm ansible_host=192.168.56.20

    [backend]
    backend-vm ansible_host=192.168.56.21

    [frontend]
    frontend-vm ansible_host=192.168.56.22
    ```
  - `group_vars/db/vars.yml` and `group_vars/db/vault.yml` — variables and secrets for the `db` group only
  - `group_vars/backend/vars.yml` and `group_vars/backend/vault.yml` — variables and secrets for the `backend` group only
  - `group_vars/frontend/vars.yml` and `group_vars/frontend/vault.yml` — variables and secrets for the `frontend` group only
  - **Three separate playbooks** — `db.yml`, `backend.yml`, `frontend.yml` — instead of one combined `site.yml`. This is intentional: it makes it structurally impossible to accidentally run database provisioning from the same command (or Jenkins job) used to deploy an application tier
  - `roles/` — one subdirectory per role: `db/`, `backend/`, `frontend/`
- Use the standard Ansible role directory layout for each role (`tasks/`, `handlers/`, `defaults/`, `templates/` as needed)

**Acceptance Criteria:**
- [ ] `ansible.cfg` created with inventory path and connection defaults configured
- [ ] Static inventory `inventory/hosts.ini` created with three groups: `db`, `backend`, `frontend`
- [ ] Three separate playbooks created: `db.yml`, `backend.yml`, `frontend.yml` (no combined `site.yml`)
- [ ] Role directories created with standard Ansible layout (`db`, `backend`, `frontend`)
- [ ] Per-group `group_vars` directories created, keeping each tier's variables and vault file separate

**Resources:**
- [Ansible Sample Directory Layout](https://docs.ansible.com/ansible/latest/tips_tricks/sample_setup.html)
- [Ansible Static Inventory](https://docs.ansible.com/ansible/latest/user_guide/intro_inventory.html)
- [Ansible `group_vars`/`host_vars` Per-Group Directories](https://docs.ansible.com/ansible/latest/user_guide/intro_inventory.html#organizing-host-and-group-variables)
- [Ansible Roles](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_reuse_roles.html)

### Subtask 3.2: Configure Variables and Ansible Vault — With Deliberate Separation Per Tier

**Goal:** Keep the database tier's secrets completely separate from what Jenkins can ever access

**Task Description:**
- In `group_vars/db/vars.yml`: `mysql_bind_address: 192.168.56.20` (the VM's own host-only IP, **not** `127.0.0.1`, since the backend now connects over the network), `backend_vm_ip: 192.168.56.21` (used to scope the firewall rule)
- In `group_vars/db/vault.yml` (encrypted with **its own, separate** Vault password, known only to you): `vault_mysql_root_password`, `vault_mysql_database`, `vault_mysql_user`, `vault_mysql_password`
- In `group_vars/backend/vars.yml`: `nexus_base_url`, `nexus_maven_repo: maven-releases`, `backend_artifact_version` (default version, overridden at deploy time), `backend_install_dir: /opt/backend`, `backend_service_user: backend`, `java_package: openjdk-17-jdk`, `db_host: 192.168.56.20`, `db_port: 3306`
- In `group_vars/backend/vault.yml` (encrypted with a **second** Vault password — the one Jenkins will be given): `vault_db_username`, `vault_db_password`, `vault_db_name` (matching what you set in `db/vault.yml` — document this manual synchronization step clearly, since the two vault files are intentionally not shared), `vault_nexus_username`, `vault_nexus_password`
- In `group_vars/frontend/vars.yml`: `nexus_base_url`, `nexus_raw_repo: raw-releases`, `frontend_artifact_version` (default), `frontend_web_root: /var/www/frontend`, `backend_host: 192.168.56.21`, `backend_port: 8080`
- In `group_vars/frontend/vault.yml` (encrypted with the **same** Vault password as `backend/vault.yml`, so Jenkins only ever needs one vault password): `vault_nexus_username`, `vault_nexus_password`
- Commit `*.vault.yml.example` files (unencrypted, with placeholder values) for all three groups
- Document, in `docs/vault-separation.md`, exactly which vault password unlocks which files, and confirm explicitly that the `db` vault password is **never** given to Jenkins

**Acceptance Criteria:**
- [ ] `db` group's variables and vault file are completely separate from `backend`/`frontend`
- [ ] `backend` and `frontend` vault files share one Vault password (the one Jenkins will use); `db`'s vault file uses a different password that Jenkins never receives
- [ ] All vault files have a committed `.example` counterpart with placeholder values
- [ ] Vault separation documented, with an explicit statement that Jenkins cannot decrypt `db/vault.yml`

**Resources:**
- [Ansible Vault](https://docs.ansible.com/ansible/latest/vault_guide/index.html)
- [Ansible Vault IDs (multiple vault passwords)](https://docs.ansible.com/ansible/latest/vault_guide/vault_managing_passwords.html)

---

## Task 4: Ansible Playbook — Database Provisioning (Manual, Not via Jenkins) (Optional)

**Objective:** Install and configure MySQL on `db-vm` as a native service, run **by hand**, and never wired into Jenkins

> **This task is run manually, from your own workstation, using the `ansible_db_key` from Task 2.2.** At no point does `backend.yml`, `frontend.yml`, any Jenkinsfile, or any Jenkins job reference `db.yml` or `db-vm`. If you find yourself tempted to add a "deploy database" stage to a pipeline, that is a sign to re-read this task's objective.

### Subtask 4.1: `db` Role — Install and Secure MySQL

**Goal:** Install MySQL Server from the distribution's package repository and lock it down to only the backend VM

**Task Description:**
- Install the `mysql-server` package and the `python3-pymysql` package (required by Ansible's `community.mysql` modules)
- Enable and start the `mysql` service
- Template `/etc/mysql/mysql.conf.d/mysqld.cnf` (or add an override file) to set `bind-address = {{ mysql_bind_address }}` (the VM's host-only IP), so MySQL listens on the host-only network but nowhere else (not on the NAT interface, not on `0.0.0.0`)
- Add a `ufw` rule (via `community.general.ufw`) allowing `3306/tcp` **only** from `{{ backend_vm_ip }}`
- Set the MySQL root password using `community.mysql.mysql_user` (idempotently, using `vault_mysql_root_password`)
- Remove the anonymous MySQL user and the test database (the same hardening steps `mysql_secure_installation` performs, done idempotently through Ansible instead of interactively)
- Add a handler to restart `mysql` when the configuration file changes

**Acceptance Criteria:**
- [ ] MySQL Server installed and running on `db-vm`
- [ ] MySQL bound to the host-only IP, reachable only from `backend-vm` (confirmed with a connection attempt from a third machine, which must fail)
- [ ] Root password set idempotently via Ansible
- [ ] Anonymous users and test database removed
- [ ] Role is idempotent

**Resources:**
- [`community.mysql` Collection](https://docs.ansible.com/ansible/latest/collections/community/mysql/index.html)
- [`community.mysql.mysql_user`](https://docs.ansible.com/ansible/latest/collections/community/mysql/mysql_user_module.html)
- [`community.general.ufw`](https://docs.ansible.com/ansible/latest/collections/community/general/ufw_module.html)
- [MySQL `bind-address` Documentation](https://dev.mysql.com/doc/refman/8.0/en/server-system-variables.html#sysvar_bind_address)

### Subtask 4.2: `db` Role — Create the Application Database and User

**Goal:** Provision the database and credentials the backend will use

**Task Description:**
- Use `community.mysql.mysql_db` to create the application database (name from `vault_mysql_database`)
- Use `community.mysql.mysql_user` to create the application database user (from `vault_mysql_user`/`vault_mysql_password`), with the host clause scoped to `{{ backend_vm_ip }}` (e.g., `'app_user'@'192.168.56.21'`) rather than `'%'`, and with privileges limited to only that database
- Record these exact values in `group_vars/backend/vault.yml` as well (Subtask 3.2) so the backend role can use the same credentials

**Acceptance Criteria:**
- [ ] Application database created
- [ ] Application database user created, scoped to connect only from `backend-vm`'s IP, with privileges limited to that database
- [ ] Database/user creation tasks are idempotent
- [ ] Credentials sourced exclusively from Ansible Vault variables

**Resources:**
- [`community.mysql.mysql_db`](https://docs.ansible.com/ansible/latest/collections/community/mysql/mysql_db_module.html)

### Subtask 4.3: Run the Database Playbook Manually and Verify

**Goal:** Provision `db-vm` and confirm the access restrictions actually hold

**Task Description:**
- Run `ansible-playbook -i inventory/hosts.ini db.yml --vault-password-file <your-db-vault-password-file>` directly from your workstation
- Document this exact command in `docs/db-provisioning.md`, along with a note on how often it needs to be re-run (only when the database configuration itself changes — not on every application release)
- Verify from `backend-vm`: `mysql -h 192.168.56.20 -u <app_user> -p` connects successfully
- Verify from the host machine (or any other machine on the host-only network that is not `backend-vm`): the same connection attempt is refused, confirming the firewall + MySQL user host-scoping both work

**Acceptance Criteria:**
- [ ] `db.yml` runs successfully and idempotently when executed manually
- [ ] Connection from `backend-vm` to MySQL succeeds
- [ ] Connection attempt from any other host is refused
- [ ] Manual execution procedure documented

---

## Task 5: Ansible Role — Backend (Java + systemd Service) (Optional)

**Objective:** Install Java on `backend-vm`, fetch the backend JAR built by the CI pipeline from Nexus, and run it as a native `systemd` service connecting to `db-vm` over the network

### Subtask 5.1: `backend` Role — Install Java and Configure the Firewall

**Goal:** Prepare `backend-vm` with everything the backend service needs from the host

**Task Description:**
- Install `{{ java_package }}` (OpenJDK 17 — matching the Spring Boot backend's runtime requirement from Homework 5.2)
- Create the dedicated `{{ backend_service_user }}` system user (no login shell, no home directory needed) that the backend service will run as
- Add `ufw` rules allowing `22/tcp` from `jenkins-vm`/your workstation and `8080/tcp` from `{{ frontend_vm_ip }}` and the host machine
- Make every task idempotent

**Acceptance Criteria:**
- [ ] OpenJDK 17 installed and `java -version` confirms it on `backend-vm`
- [ ] Dedicated backend system user created
- [ ] Firewall rules configured as specified
- [ ] Role is idempotent

**Resources:**
- [Ansible `apt` Module](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/apt_module.html)
- [Ansible `user` Module](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/user_module.html)
- [`community.general.ufw`](https://docs.ansible.com/ansible/latest/collections/community/general/ufw_module.html)

### Subtask 5.2: Fetch the Backend Artifact from Nexus

**Goal:** Download the exact JAR version produced by the CI pipeline

**Task Description:**
- Use the `community.general.maven_artifact` module to download `backend-{{ backend_artifact_version }}.jar` from `{{ nexus_base_url }}` / `{{ nexus_maven_repo }}`, authenticating with the vault-protected Nexus credentials
- `backend_artifact_version` must be overridable from the command line (`--extra-vars "backend_artifact_version=1.2.3"`), with a sensible default in `group_vars/backend/vars.yml`
- Save the downloaded JAR to a versioned path, e.g. `{{ backend_install_dir }}/releases/backend-{{ backend_artifact_version }}.jar`
- Register the download task's result so a later task can tell whether a *new* file was actually fetched (used to drive the restart handler)

**Acceptance Criteria:**
- [ ] Backend JAR downloaded from the Nexus Maven repository using the parametrized version
- [ ] Artifact stored at a versioned path (not overwriting previous versions)
- [ ] Re-running with the same version does not needlessly re-download or report a change

**Resources:**
- [`community.general.maven_artifact`](https://docs.ansible.com/ansible/latest/collections/community/general/maven_artifact_module.html)

### Subtask 5.3: Deploy and Run the Backend as a systemd Service

**Goal:** Point a `systemd` service at the downloaded JAR, connected to `db-vm` over the network

**Task Description:**
- Create/update a symlink `{{ backend_install_dir }}/current` → the versioned JAR path from Subtask 5.2 (an atomic way to reference "whatever is currently deployed," and a trivial rollback path: just repoint the symlink)
- Template a systemd unit file `backend.service.j2` to `/etc/systemd/system/backend.service`:
  - `User={{ backend_service_user }}`
  - `ExecStart=/usr/bin/java -jar {{ backend_install_dir }}/current/backend.jar`
  - Environment variables: `DB_URL={{ db_host }}` (`db-vm`'s host-only IP — **not** `localhost`, since the database is now on a separate VM), `DB_PORT={{ db_port }}`, `DB_USERNAME`, `DB_PASSWORD`, `DB_NAME` (from the `backend/vault.yml` variables, matching what was configured in Task 4.2)
  - `Restart=on-failure`, `RestartSec=5`
- Reload the systemd daemon (`systemd` module with `daemon_reload: true`) whenever the unit file changes
- Enable and start the `backend` service
- Before starting the backend, add a task that waits for MySQL to be ready using the `wait_for` module against `{{ db_host }}:{{ db_port }}` — the network equivalent of the readiness check, now that the database is remote
- Add a handler `restart backend` that restarts the service only when the JAR symlink target actually changes
- Add a health check using the `uri` module against `http://localhost:8080/tags`

**Acceptance Criteria:**
- [ ] Backend running on `backend-vm` as a `systemd` service, owned by the dedicated backend user
- [ ] Backend successfully connects to MySQL on `db-vm` over the host-only network
- [ ] Backend only starts after `db-vm:3306` is accepting connections
- [ ] Health check against `/tags` passes
- [ ] Service restarts only when the deployed artifact version actually changes (idempotent otherwise)
- [ ] `curl http://192.168.56.21:8080/tags` returns a valid response from the host machine
- [ ] `systemctl status backend` shows the service active and enabled on boot

**Resources:**
- [Ansible `systemd` Module](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/systemd_service_module.html)
- [Ansible `template` Module](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/template_module.html)
- [Ansible `wait_for` Module](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/wait_for_module.html)
- [Ansible `uri` Module](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/uri_module.html)
- [Ansible Handlers](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_handlers.html)
- [systemd Unit File Basics](https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html)

---

## Task 6: Ansible Role — Frontend (Nginx + Reverse Proxy) (Optional)

**Objective:** Install nginx on `frontend-vm`, fetch the frontend build archive from Nexus, and serve it while reverse-proxying API calls to `backend-vm`

### Subtask 6.1: `frontend` Role — Install Nginx and Configure the Firewall

**Goal:** Prepare `frontend-vm` with everything the frontend needs from the host

**Task Description:**
- Install `nginx`
- Enable and start the `nginx` service
- Add `ufw` rules allowing `22/tcp` from `jenkins-vm`/your workstation and `80/tcp` from the host-only network and the host machine
- Make every task idempotent

**Acceptance Criteria:**
- [ ] Nginx installed, enabled, and running on `frontend-vm`
- [ ] Firewall rules configured as specified
- [ ] Role is idempotent

**Resources:**
- [Ansible `apt` Module](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/apt_module.html)
- [`community.general.ufw`](https://docs.ansible.com/ansible/latest/collections/community/general/ufw_module.html)

### Subtask 6.2: Fetch the Frontend Artifact from Nexus

**Goal:** Download the exact frontend build version produced by the CI pipeline

**Task Description:**
- Use the `get_url` module (with HTTP basic auth from the vault-protected Nexus credentials) to download `frontend-{{ frontend_artifact_version }}.zip` from the Nexus Raw repository (`{{ nexus_base_url }}/repository/{{ nexus_raw_repo }}/...`)
- `frontend_artifact_version` must be overridable the same way as `backend_artifact_version`
- Use the `unarchive` module to extract the archive into a versioned directory, e.g. `{{ frontend_web_root }}/releases/{{ frontend_artifact_version }}/`
- Register the download/extract result for use by the handler in Subtask 6.3

**Acceptance Criteria:**
- [ ] Frontend archive downloaded from the Nexus Raw repository using the parametrized version
- [ ] Archive extracted into a versioned directory (not overwriting previous versions)

**Resources:**
- [Ansible `get_url` Module](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/get_url_module.html)
- [Ansible `unarchive` Module](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/unarchive_module.html)

### Subtask 6.3: Serve the Frontend and Reverse-Proxy to `backend-vm`

**Goal:** Point nginx at the extracted build and proxy API calls to the backend VM over the network

**Task Description:**
- Create/update a symlink `{{ frontend_web_root }}/current` → the versioned directory from Subtask 6.2 (same atomic-cutover and rollback pattern as the backend)
- Template an nginx server block (`frontend.conf.j2`) to `/etc/nginx/sites-available/frontend.conf`:
  - `root {{ frontend_web_root }}/current;`
  - SPA fallback: `try_files $uri /index.html;` so React Router's client-side routes work on refresh
  - `location /api/ { proxy_pass http://{{ backend_host }}:{{ backend_port }}/; ... }` (**`backend-vm`'s host-only IP, not `localhost`**, since the backend now runs on a separate VM) with the standard proxy headers (`Host`, `X-Real-IP`, `X-Forwarded-For`, `X-Forwarded-Proto`) — the same reverse-proxy approach built in Homework 4, now pointed across the network instead of at a sibling container
  - A simple health check `location`
- Symlink `/etc/nginx/sites-available/frontend.conf` into `/etc/nginx/sites-enabled/`, and remove the default nginx site
- Add a handler `reload nginx` (`systemd`/`service` module, `state: reloaded`) that fires when the config template or the `current` symlink changes
- Add a health check using the `uri` module against `http://localhost/`

**Acceptance Criteria:**
- [ ] Frontend served by `frontend-vm`'s nginx from the `current` symlink target
- [ ] SPA client-side routing works (refreshing a non-root route does not 404)
- [ ] `/api/*` requests are correctly proxied across the network to `backend-vm:8080`
- [ ] nginx reloads only when the configuration or deployed version actually changes
- [ ] Opening `http://192.168.56.22/` in a browser loads the RealWorld application and successfully calls the backend API (verified by viewing the global article feed/tags)

**Resources:**
- [Nginx Reverse Proxy Guide](https://docs.nginx.com/nginx/admin-guide/web-server/reverse-proxy/)
- [Nginx `try_files` Directive](https://nginx.org/en/docs/http/ngx_http_core_module.html#try_files)

---

## Task 7: Playbook Verification Across All Three VMs (Optional)

**Objective:** Confirm each playbook works correctly and idempotently, in isolation, before wiring any of them into Jenkins

### Subtask 7.1: Run Each Playbook Individually and Verify Idempotency

**Goal:** Prove `db.yml`, `backend.yml`, and `frontend.yml` each work correctly on their own

**Task Description:**
- Run `db.yml` manually once (per Task 4.3) — this does not need to be repeated for every test cycle
- Run `backend.yml` against `backend-vm` from a clean VM state; verify it completes successfully
- Run `backend.yml` a second time immediately; verify Ansible reports no unexpected changes
- Run `frontend.yml` against `frontend-vm` from a clean VM state; verify it completes successfully
- Run `frontend.yml` a second time immediately; verify no unexpected changes
- Confirm that running `backend.yml` never touches `frontend-vm` or `db-vm`, and that running `frontend.yml` never touches `backend-vm` or `db-vm` — this isolation is the whole point of splitting the tiers across separate VMs and playbooks

**Acceptance Criteria:**
- [ ] `backend.yml` runs successfully and idempotently against `backend-vm` only
- [ ] `frontend.yml` runs successfully and idempotently against `frontend-vm` only
- [ ] Neither playbook has any effect on a VM outside its own tier

### Subtask 7.2: Manual End-to-End Application Verification

**Goal:** Confirm the deployed application is fully functional across all three VMs

**Task Description:**
- From the host machine, open `http://192.168.56.22/` (`frontend-vm`) in a browser
- Register a new user, log in, create an article, add a comment, and favorite an article — exercising the core RealWorld features end-to-end
- Verify `systemctl status mysql` on `db-vm`, `systemctl status backend` on `backend-vm`, and `systemctl status nginx` on `frontend-vm` all report active/running
- Capture screenshots of the running application and the service status output from all three VMs

**Acceptance Criteria:**
- [ ] Full RealWorld application flow works end-to-end across the three VMs
- [ ] All three services reported active and running on their respective VMs
- [ ] Screenshots captured

---

## Task 8: Jenkins Credentials and Ansible Integration (Optional)

**Objective:** Prepare Jenkins to run the backend and frontend playbooks — and only those — against their respective VMs

### Subtask 8.1: Install and Verify Ansible on the Jenkins Side

**Goal:** Make `ansible-playbook` available wherever the CD pipelines will execute

**Task Description:**
- Install Ansible and the `community.general` collection on `jenkins-vm` (the recommended control node) — or configure the pipelines to use an agent/Docker image that already includes Ansible and this collection
- Verify `ansible --version` and `ansible-galaxy collection list` succeed on the chosen control node
- From `jenkins-vm`, manually run `ansible backend -i inventory/hosts.ini -m ping` and `ansible frontend -i inventory/hosts.ini -m ping` to confirm connectivity before wiring any pipeline
- Confirm that `jenkins-vm` has **no** SSH key capable of reaching `db-vm` (re-verify the Task 2.2 isolation from the Jenkins side)

**Acceptance Criteria:**
- [ ] Ansible and the `community.general` collection installed on the Jenkins control node
- [ ] Manual `ansible ... -m ping` succeeds from the Jenkins side against `backend-vm` and `frontend-vm`
- [ ] Confirmed `jenkins-vm` cannot reach `db-vm` at all

**Resources:**
- [Ansible Installation Guide](https://docs.ansible.com/ansible/latest/installation_guide/index.html)

### Subtask 8.2: Configure Jenkins Credentials for Deployment

**Goal:** Store the SSH key, Vault password, and Nexus credentials securely in Jenkins — scoped only to what the two pipelines need

**Task Description:**
- Add Jenkins credentials under Manage Jenkins → Credentials:
  - **SSH private key for `backend-vm`/`frontend-vm`**: Kind: `SSH Username with private key`, ID: `cd-vms-ssh-key` (this is the `ansible_cd_key` private key from Task 2.2 — **not** `ansible_db_key`)
  - **Ansible Vault password**: Kind: `Secret text`, ID: `ansible-vault-password` — this unlocks `backend/vault.yml` and `frontend/vault.yml` only; the `db/vault.yml` password is never added to Jenkins
  - Reuse the existing `nexus-credentials` from Homework 5.2 for downloading artifacts from the Maven/Raw repositories
- Confirm none of these secrets are ever echoed in plain text in pipeline logs

**Acceptance Criteria:**
- [ ] `cd-vms-ssh-key` credential added to Jenkins (backend/frontend key only)
- [ ] `ansible-vault-password` credential added to Jenkins (backend/frontend vault password only)
- [ ] `nexus-credentials` reused and available to both pipelines
- [ ] No secret values appear in plain text in Jenkins logs or configuration
- [ ] Confirmed no `db-vm` credential or `db` vault password exists anywhere in Jenkins

**Resources:**
- [Jenkins Credentials Management](https://www.jenkins.io/doc/book/using/using-credentials/)
- [SSH Agent Plugin](https://plugins.jenkins.io/ssh-agent/)

---

## Task 9: Jenkins Backend CD Pipeline (Optional)

**Objective:** Build an independently parametrized Jenkins pipeline that deploys a chosen backend version to `backend-vm`

### Subtask 9.1: Create the Declarative Backend CD Pipeline

**Goal:** Implement `Jenkinsfile.backend-cd` with a Nexus-driven version picker

**Task Description:**
- Create `Jenkinsfile.backend-cd` as a declarative pipeline
- Add a dynamic choice parameter `BACKEND_ARTIFACT_VERSION` using the **Active Choices plugin** (`uno-choice`, already used for dynamic branch selection in Homework 5.2): configure a Groovy script parameter that calls the Nexus REST Search API (e.g., `GET {{ nexus_base_url }}/service/rest/v1/search?repository=maven-releases&name=backend`), parses the JSON response, extracts the list of available `version` values, sorts them (newest first), and returns them as the dropdown's options
- Define pipeline stages:
  1. **Checkout** — check out the repository containing the `ansible/` directory
  2. **Ansible Connectivity Check** — run `ansible backend -i inventory/hosts.ini -m ping` using the `cd-vms-ssh-key` credential (via the `sshagent` step) to fail fast if `backend-vm` is unreachable
  3. **Deploy** — run `ansible-playbook -i inventory/hosts.ini backend.yml --extra-vars "backend_artifact_version=${params.BACKEND_ARTIFACT_VERSION}"`, with the Vault password supplied via `--vault-password-file` built from the `ansible-vault-password` credential
  4. **Health Check** — `curl` the backend `/tags` endpoint on `backend-vm` and fail the pipeline if it does not return a successful status
  5. **Post actions** — report success/failure clearly in the pipeline summary
- Test the pipeline manually, selecting different versions from the dropdown each time, and confirm the correct version gets deployed

**Acceptance Criteria:**
- [ ] `Jenkinsfile.backend-cd` created with a Nexus-driven `BACKEND_ARTIFACT_VERSION` dropdown parameter
- [ ] Checkout, connectivity check, deploy, and health check stages all implemented
- [ ] Pipeline only ever targets `backend-vm` — never `frontend-vm` or `db-vm`
- [ ] Vault password and SSH key supplied through Jenkins credentials, never hardcoded
- [ ] Selecting a specific version from the dropdown correctly deploys that version and passes the health check

**Resources:**
- [Jenkins Pipeline Syntax](https://www.jenkins.io/doc/book/pipeline/syntax/)
- [Active Choices Plugin](https://plugins.jenkins.io/uno-choice/)
- [Nexus REST API — Search](https://help.sonatype.com/repomanager3/integrations/rest-and-integration-api/search-api)
- [Jenkins `withCredentials` Step](https://www.jenkins.io/doc/pipeline/steps/credentials-binding/)

### Subtask 9.2: Verify the Backend Pipeline Is Fully Isolated

**Goal:** Confirm the backend pipeline cannot affect the frontend or database tiers

**Task Description:**
- Trigger `backend-cd` and confirm, via the pipeline console log, that it only connects to `backend-vm`
- Confirm `frontend-vm`'s `systemctl status nginx` and content are completely unaffected by a `backend-cd` run
- Confirm no step in `Jenkinsfile.backend-cd` references `db.yml`, `db-vm`, or any database vault file

**Acceptance Criteria:**
- [ ] Backend pipeline execution verified to touch only `backend-vm`
- [ ] No cross-tier side effects observed

---

## Task 10: Jenkins Frontend CD Pipeline (Optional)

**Objective:** Build an independently parametrized Jenkins pipeline that deploys a chosen frontend version to `frontend-vm`

### Subtask 10.1: Create the Declarative Frontend CD Pipeline

**Goal:** Implement `Jenkinsfile.frontend-cd` with a Nexus-driven version picker, mirroring the backend pipeline's structure

**Task Description:**
- Create `Jenkinsfile.frontend-cd` as a declarative pipeline
- Add a dynamic choice parameter `FRONTEND_ARTIFACT_VERSION` using the Active Choices plugin, with a Groovy script that queries the Nexus REST Search API for the `raw-releases` repository and the `frontend` component, returning the available version strings as dropdown options
- Define pipeline stages:
  1. **Checkout**
  2. **Ansible Connectivity Check** — `ansible frontend -i inventory/hosts.ini -m ping`
  3. **Deploy** — `ansible-playbook -i inventory/hosts.ini frontend.yml --extra-vars "frontend_artifact_version=${params.FRONTEND_ARTIFACT_VERSION}"`
  4. **Health Check** — `curl` the frontend `/` endpoint on `frontend-vm`
  5. **Post actions**
- Test the pipeline manually with different selected versions

**Acceptance Criteria:**
- [ ] `Jenkinsfile.frontend-cd` created with a Nexus-driven `FRONTEND_ARTIFACT_VERSION` dropdown parameter
- [ ] All stages implemented, mirroring the backend pipeline's structure
- [ ] Pipeline only ever targets `frontend-vm` — never `backend-vm` or `db-vm`
- [ ] Selecting a specific version from the dropdown correctly deploys that version and passes the health check

**Resources:**
- [Jenkins Pipeline Syntax](https://www.jenkins.io/doc/book/pipeline/syntax/)
- [Active Choices Plugin](https://plugins.jenkins.io/uno-choice/)
- [Nexus REST API — Search](https://help.sonatype.com/repomanager3/integrations/rest-and-integration-api/search-api)

### Subtask 10.2: Verify the Frontend Pipeline Is Fully Isolated

**Goal:** Confirm the frontend pipeline cannot affect the backend or database tiers

**Task Description:**
- Trigger `frontend-cd` and confirm, via the pipeline console log, that it only connects to `frontend-vm`
- Confirm `backend-vm`'s `systemctl status backend` and the running JAR version are completely unaffected by a `frontend-cd` run
- Confirm no step in `Jenkinsfile.frontend-cd` references `db.yml`, `db-vm`, or any database vault file

**Acceptance Criteria:**
- [ ] Frontend pipeline execution verified to touch only `frontend-vm`
- [ ] No cross-tier side effects observed

---

## Task 11: Chain Both CD Pipelines to CI and Test End-to-End (Optional)

**Objective:** Trigger each CD pipeline automatically from its matching CI pipeline, and prove the two deploy independently

### Subtask 11.1: Chain Each CD Pipeline to Its CI Pipeline

**Goal:** Trigger `backend-cd` after the backend CI pipeline publishes a new artifact, and `frontend-cd` after the frontend CI pipeline does the same — independently of each other

**Task Description:**
- Add a `post { success { ... } }` block at the end of the **backend** Jenkinsfile from Homework 5.2 that calls the `build job:` step to trigger `backend-cd`, passing the version just published to Nexus as the `BACKEND_ARTIFACT_VERSION` parameter — restricted to the `main`/production branch only
- Add the equivalent block to the **frontend** Jenkinsfile from Homework 5.2, triggering `frontend-cd` with `FRONTEND_ARTIFACT_VERSION`
- Confirm the two chains are completely independent: a backend-only commit must never trigger `frontend-cd`, and a frontend-only commit must never trigger `backend-cd`
- Document the triggering mechanism for both chains

**Acceptance Criteria:**
- [ ] Backend CI → `backend-cd` triggers automatically with the correct version, and only the correct version
- [ ] Frontend CI → `frontend-cd` triggers automatically with the correct version, and only the correct version
- [ ] A backend-only change never triggers `frontend-cd`, and vice versa
- [ ] Both triggering mechanisms documented

**Resources:**
- [Jenkins `build` Step (Pipeline: Build Step plugin)](https://www.jenkins.io/doc/pipeline/steps/pipeline-build-step/)
- [Jenkins Build Triggers](https://www.jenkins.io/doc/book/pipeline/syntax/#triggers)

### Subtask 11.2: Test the Complete CI → CD Flow End-to-End, for Each Tier Independently

**Goal:** Prove that a code change in either tier flows automatically to the right VM, and only the right VM

**Task Description:**
- Make a small, visible change to the **backend only** (e.g., a version string returned by an endpoint), commit it to the production branch, and observe: backend CI publishes a new version → `backend-cd` triggers automatically → `backend-vm` is updated → `frontend-vm` is untouched
- Make a small, visible change to the **frontend only** (e.g., a UI label), commit it, and observe the mirror image: frontend CI publishes → `frontend-cd` triggers → `frontend-vm` is updated → `backend-vm` is untouched
- Re-run either CD pipeline a second time with the same version and confirm Ansible reports the deployment as already up to date (no unnecessary service restart)
- Document the full test for both tiers, including timestamps and screenshots of each stage

**Acceptance Criteria:**
- [ ] End-to-end CI→CD flow verified independently for the backend
- [ ] End-to-end CI→CD flow verified independently for the frontend
- [ ] Each flow updates only its own VM, confirmed by evidence
- [ ] Re-running either CD pipeline with an unchanged version does not needlessly restart services
- [ ] Full flow documented with evidence for both tiers

---

## Acceptance Criteria

### Required: Task 1 — Ansible Playbook for Nginx
- [ ] VirtualBox VM created with Guest Additions installed, appropriately grouped
- [ ] Ansible dynamic inventory configured for VirtualBox (`community.general.virtualbox`)
- [ ] Ansible playbook created and structured properly
- [ ] Nginx installed and configured via Ansible using dynamic inventory
- [ ] OpenWeatherMap API integration working
- [ ] Jinja2 template created for HTML page
- [ ] Weather information displayed on HTML page
- [ ] Handler created and triggers nginx restart
- [ ] Playbook is idempotent
- [ ] HTML page accessible via HTTP
- [ ] Dynamic inventory discovery working correctly

### Optional: Tasks 2-11 — CD Implementation for Mock Project
- [ ] `db-vm`, `backend-vm`, and `frontend-vm` created in VirtualBox with correct resources and networking
- [ ] Separate SSH keys used for `db-vm` versus `backend-vm`/`frontend-vm`; Jenkins never receives the `db-vm` key
- [ ] Firewall rules match the documented access matrix; `jenkins-vm` cannot reach `db-vm` at all; MySQL reachable only from `backend-vm`
- [ ] Role-based Ansible project created with three per-tier inventory groups, separate `group_vars`, and separate Vault files/passwords per tier
- [ ] `db` role installs and secures native MySQL — run **manually only, never from Jenkins**
- [ ] `backend` role installs Java and runs the CI-published JAR as a `systemd` service, connected to `db-vm` over the network
- [ ] `frontend` role installs nginx and serves the CI-published build, reverse-proxying to `backend-vm` over the network
- [ ] All three playbooks run successfully and idempotently, each affecting only its own VM
- [ ] Full RealWorld application stack functions correctly end-to-end across the three VMs, with no Docker involved anywhere
- [ ] Jenkins credentials configured for the backend/frontend SSH key, Ansible Vault password, and Nexus — with no database credentials present anywhere in Jenkins
- [ ] **Two separate** Jenkinsfiles (`Jenkinsfile.backend-cd`, `Jenkinsfile.frontend-cd`) each implement checkout, connectivity check, deploy, and health check stages
- [ ] Both pipelines use a Nexus-driven dropdown (Active Choices plugin) to select the artifact version to deploy
- [ ] Each CD pipeline triggers automatically after its matching CI pipeline publishes a new artifact, independently of the other tier
- [ ] End-to-end CI→CD flow verified independently for both the backend and the frontend
- [ ] Deployment is idempotent — re-running either pipeline with an unchanged version does not needlessly restart services

## Submission Instructions

1. Create your repository from the template repo: use the **"Use this template"** option on the template repository and name your new repository `m5.3-cd-implementation-<your-github-username>` (replace `<your-github-username>` with your actual GitHub username, e.g. `m5.3-cd-implementation-ivanov`)

2. Create a new branch: `homework-5.3-cd-implementation`

3. Create a folder: `hw-5.3-cd-implementation/` with the following structure (the `ansible-mock-project-cd/` and `jenkins/` directories are only required if you attempt the optional track):
   ```
   hw-5.3-cd-implementation/
   ├── README.md
   ├── ansible-nginx-weather/        # Required (Task 1)
   │   ├── playbook.yml
   │   ├── vbox.yml
   │   ├── ansible.cfg
   │   ├── templates/
   │   │   └── weather.html.j2
   │   ├── handlers/ (if used)
   │   └── group_vars/ (if used)
   ├── ansible-mock-project-cd/       # Optional (Tasks 2-7)
   │   ├── ansible.cfg
   │   ├── db.yml
   │   ├── backend.yml
   │   ├── frontend.yml
   │   ├── inventory/
   │   │   └── hosts.ini
   │   ├── group_vars/
   │   │   ├── db/
   │   │   │   ├── vars.yml
   │   │   │   └── vault.yml.example
   │   │   ├── backend/
   │   │   │   ├── vars.yml
   │   │   │   └── vault.yml.example
   │   │   └── frontend/
   │   │       ├── vars.yml
   │   │       └── vault.yml.example
   │   └── roles/
   │       ├── db/
   │       ├── backend/
   │       └── frontend/
   ├── jenkins/                       # Optional (Tasks 8-11)
   │   ├── Jenkinsfile.backend-cd
   │   └── Jenkinsfile.frontend-cd
   ├── docs/
   │   ├── ansible-setup.md
   │   ├── dynamic-inventory.md
   │   ├── vm-provisioning.md             (optional track)
   │   ├── access-matrix.md               (optional track)
   │   ├── vault-separation.md            (optional track)
   │   ├── db-provisioning.md             (optional track)
   │   ├── jenkins-cd-pipelines.md        (optional track)
   │   └── end-to-end-test-results.md     (optional track)
   └── screenshots/
       ├── vbox-vm-group.png
       ├── dynamic-inventory-discovery.png
       ├── ansible-playbook-execution.png
       ├── weather-page.png
       ├── three-vms-created.png                  (optional track)
       ├── ansible-ping-backend-frontend.png      (optional track)
       ├── db-playbook-manual-run.png             (optional track)
       ├── systemctl-status-all-three-vms.png     (optional track)
       ├── frontend-app-running.png               (optional track)
       ├── jenkins-backend-cd-pipeline.png        (optional track)
       ├── jenkins-frontend-cd-pipeline.png       (optional track)
       ├── nexus-version-dropdown.png             (optional track)
       ├── ci-to-cd-trigger-chain.png             (optional track)
       └── end-to-end-verification.png            (optional track)
   ```

4. Create README.md in the root folder (`hw-5.3-cd-implementation/README.md`) with:
   - Brief overview of the homework assignment, and a clear statement of whether the optional track was attempted
   - Screenshots/evidence of the required Task 1:
     - VirtualBox VM group and Guest Additions status
     - Dynamic inventory discovery results
     - Ansible playbook execution and results
     - HTML page with weather information accessible via HTTP
   - *(If attempted)* Screenshots/evidence of the optional track:
     - All three VMs created and reachable (per their scoped keys)
     - The manual database provisioning run, and proof that Jenkins cannot reach `db-vm`
     - `systemctl status` output showing all three services healthy, each on its own VM
     - Deployed application working in the browser
     - Both Jenkins CD pipelines' structure, their Nexus version dropdowns, and successful executions
     - Evidence that each CI pipeline triggers only its matching CD pipeline

5. Include all deliverables for the required Task 1 at minimum:
   - **ansible-nginx-weather/**: Complete Ansible playbook structure (`playbook.yml`, `vbox.yml`, `ansible.cfg`, `templates/weather.html.j2`, handlers/vars/group_vars if used)
   - **docs/ansible-setup.md** and **docs/dynamic-inventory.md**
   - **screenshots/**: Screenshots for Task 1

6. *(Only if the optional track was attempted)* Additionally include:
   - **ansible-mock-project-cd/**: Complete role-based Ansible project as described in Tasks 2-7, with the three-way `db`/`backend`/`frontend` separation preserved
   - **jenkins/Jenkinsfile.backend-cd** and **jenkins/Jenkinsfile.frontend-cd**: The two independent Continuous Delivery pipeline scripts
   - The remaining `docs/` files and screenshots listed above for the optional track

7. Create a Pull Request with title: "HW 5.3: Ansible Nginx Playbook [+ CD Implementation] - [Your Name]" (append "+ CD Implementation" only if the optional track was completed)

8. Tag your trainer as reviewer

## Grading Criteria

### Criteria

1. **Dynamic Inventory and Playbook Structure (30 Points)**
   - **15 Points**: The VirtualBox dynamic inventory (`vbox.yml`, `community.general.virtualbox`) discovers the VM, the VM is placed in a VirtualBox group with Guest Additions installed, and the group is used to target the hosts; `ansible-inventory --graph` (or equivalent) output is shown.
   - **15 Points**: The playbook is well structured and organized — `ansible.cfg`, variables, templates, and handlers are separated; task names are meaningful; no hardcoded secrets.

2. **Nginx and Weather API Integration (30 Points)**
   - **15 Points**: Nginx is installed and configured via Ansible on the dynamically discovered host, and the service is enabled and running.
   - **15 Points**: Weather data is fetched from the OpenWeatherMap API with the `uri` module and stored in a variable; the API key is kept in Ansible Vault or an environment variable and never committed to the repository.

3. **Template, Handler and Idempotency (35 Points)**
   - **15 Points**: A Jinja2 template (`templates/weather.html.j2`) generates the HTML page from the API response with the `template` module, and the page is accessible via HTTP.
   - **10 Points**: A handler restarts or reloads nginx and is triggered only when the configuration or content changes.
   - **10 Points**: The playbook is idempotent — a second run reports no changes — and handles errors (for example, API failures, missing variables).

4. **Documentation and Screenshots (5 Points)**
   - **5 Points**: `README.md`, `docs/ansible-setup.md`, and `docs/dynamic-inventory.md` are complete; screenshots show the VM group, dynamic inventory discovery, the playbook execution, and the weather page; the repository and Pull Request follow the Submission Instructions.

---

### Total Points: 100 base + 50 bonus

### Bonus: Optional CD Implementation for Mock Project (Up to +50 Points)

- **+10 Points**: Three-VM provisioning (`db-vm`, `backend-vm`, `frontend-vm`) with tier isolation — firewall rules matching the access matrix, and separate SSH keys so that Jenkins never receives the `db-vm` key.
- **+15 Points**: Ansible roles for `db` (run manually only, never from Jenkins), `backend`, and `frontend`, with separate `group_vars` and Vault passwords per tier, idempotent runs, and no Docker involved anywhere.
- **+15 Points**: Two separate, independently parametrized Jenkins CD pipelines (`Jenkinsfile.backend-cd`, `Jenkinsfile.frontend-cd`) with Nexus-driven version dropdowns, connectivity checks, deploy, and health check stages.
- **+5 Points**: Automatic, independent CI→CD chaining for both tiers, verified end to end — each CI pipeline triggers only its matching CD pipeline, and each deploy updates only its own VM.
- **+5 Points**: Documentation and testing evidence for the optional track (`docs/` files and screenshots listed in the Submission Instructions).

---

### Evaluation Guidelines

- **Exceeds Expectations (90–150%)**: Task 1 is complete — dynamic inventory, a clean idempotent playbook, a working weather page, and handlers — with full documentation; the optional CD track is attempted, earning bonus credit.
- **Meets Expectations (70–89%)**: Task 1 works end to end with minor gaps in structure, error handling, idempotency, or documentation.
- **Needs Improvement (50–69%)**: Task 1 is partially complete — for example, a static inventory instead of the dynamic one, the API key committed, no handler, or the playbook is not idempotent; documentation incomplete.
- **Unsatisfactory (<50%)**: The playbook does not run or does not deploy nginx; no weather integration; documentation and evidence largely missing.

## Bonus Challenges

### Bonus challenges for the required Task 1
- Add multiple cities support in Ansible playbook
- Implement weather data caching mechanism
- Add error page configuration in nginx
- Create Ansible role for nginx configuration
- Use Ansible Vault to encrypt API keys

### Further bonus challenges for the optional CD track (on top of completing Tasks 2-11)
- Implement a blue-green-style deployment: keep the previous versioned directory/symlink around after a deploy, and have the Ansible role support an explicit "swap to previous version" mode for instant, zero-rebuild rollback
- Implement automated rollback: on a failed health check, have each CD pipeline automatically redeploy the last known-good artifact version for its own tier
- Add Molecule tests for the `db`, `backend`, and `frontend` Ansible roles
- Integrate `ansible-lint`/`yamllint` as a pipeline stage before deployment
- Add a second environment: `staging` inventory groups and VMs for all three tiers, plus an `ENVIRONMENT` choice parameter in both Jenkins pipelines
- Add deployment notifications (Slack or email) on pipeline success/failure, per tier
- Skip redeploying a component entirely when the downloaded artifact's checksum matches the currently deployed version
- Add a database **backup** playbook (also run manually, never from Jenkins) that snapshots `db-vm`'s data before any manual schema change

## Resources

### Required Task 1
- [Ansible Documentation](https://docs.ansible.com/)
- [Ansible Modules](https://docs.ansible.com/ansible/latest/modules/modules_by_category.html)
- [`community.general.virtualbox` Inventory Plugin](https://docs.ansible.com/ansible/latest/collections/community/general/virtualbox_inventory.html)
- [Jinja2 Template Documentation](https://jinja.palletsprojects.com/)
- [OpenWeatherMap API](https://openweathermap.org/api)

### Optional CD Track
- [`community.mysql` Collection](https://docs.ansible.com/ansible/latest/collections/community/mysql/index.html)
- [`community.general.maven_artifact`](https://docs.ansible.com/ansible/latest/collections/community/general/maven_artifact_module.html)
- [Ansible `systemd` Module](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/systemd_service_module.html)
- [Ansible Vault Guide](https://docs.ansible.com/ansible/latest/vault_guide/index.html)
- [Ansible Vault IDs (multiple vault passwords)](https://docs.ansible.com/ansible/latest/vault_guide/vault_managing_passwords.html)
- [Ansible Handlers](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_handlers.html)
- [Jenkins Pipeline Syntax](https://www.jenkins.io/doc/book/pipeline/syntax/)
- [Active Choices Plugin](https://plugins.jenkins.io/uno-choice/)
- [Nexus REST API — Search](https://help.sonatype.com/repomanager3/integrations/rest-and-integration-api/search-api)
- [Jenkins Credentials Binding](https://www.jenkins.io/doc/pipeline/steps/credentials-binding/)
- [VirtualBox User Manual](https://www.virtualbox.org/manual/UserManual.html)

## Tips

### Required Task 1
- **Ansible Best Practices**: Use handlers for service restarts, keep playbooks idempotent, use variables for configuration
- **Dynamic Inventory**: Test inventory discovery frequently, use the VirtualBox group effectively for filtering, verify `VBoxManage` works from the exact machine Ansible runs on
- **API Key Security**: Store OpenWeatherMap API key in Ansible Vault or environment variables, never commit secrets to repository
- **Template Design**: Create responsive HTML design for better user experience, test templates with sample data
- **Error Handling**: Implement proper error handling throughout the playbook

### Optional CD Track
- **The three-VM, three-playbook split is the whole point** — resist any temptation to merge `db.yml` back into a shared playbook "for convenience"; the separation is what makes "Jenkins can never touch the database" an enforceable fact rather than a policy nobody checks
- **Two separate vault passwords is a feature, not overhead** — it is what actually guarantees Jenkins cannot decrypt database secrets, even by accident
- **Symlinks are your best friend for atomic cutovers and rollback** — download every version to its own directory, then flip a single `current` symlink
- **Sequence startup explicitly** — use `wait_for` against `db-vm`'s host-only IP and port before starting the backend
- **Verify firewall scoping with a real negative test** — don't just trust the `ufw` rule; actually attempt a connection from a host that should be refused, for both MySQL and SSH to `db-vm`
- **Test idempotency after every role**, not just at the end
- **Keep both Vault passwords out of the repository** — use `--vault-password-file` pointed at files injected by Jenkins credentials (backend/frontend only) or kept locally (db), never commit either password
- **Version your artifacts consistently with Homework 5.2** — both CD pipelines' dropdown values must match the exact version strings published to the Nexus Maven/Raw repositories
- **Test each pipeline's isolation explicitly** — after every pipeline run, check the *other* tier's VM and confirm nothing changed there
