## Rubric for Homework 5.3: Ansible Nginx Playbook and CD Implementation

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
