# Homework 5.3 — Ansible nginx weather page

This project implements the required Ansible task. A VirtualBox VM in the `nginx_weather` group is discovered through the `community.general.virtualbox` inventory plugin. Ansible installs nginx and renders a weather page for Gomel using OpenWeatherMap Current Weather Data. The optional CD implementation is not included.

The playbook obtains the API key from the `OPENWEATHER_API_KEY` environment variable on the control node. Do not commit the key, SSH private keys, or other credentials. The weather data is fetched when the playbook runs; the page does not automatically refresh between runs. Its retrieval timestamp is retained when the API returns the same observation, so an unchanged second run does not rewrite the page.

The VM uses Ubuntu 22.04, one vCPU, 1 GiB RAM and a 10 GiB virtual disk. Its first network adapter provides NAT connectivity; the second is attached to the VirtualBox host-only network at `192.168.56.13`. Guest Additions provide the host-only address to the inventory plugin. On the Windows workstation, the Ansible control node runs in Ubuntu WSL and uses a small `VBoxManage` wrapper to invoke the Windows host's VirtualBox installation.

See [Ansible setup](docs/ansible-setup.md), [dynamic inventory](docs/dynamic-inventory.md), and [verification](docs/verification.md) for setup details and results. The project is under `ansible-nginx-weather/`. For a new host, provision a VM and install the public SSH key and Guest Additions as documented before running the playbook.

![VirtualBox group and running VM](screenshots/vbox-vm-group.jpg)

![Weather page using OpenWeatherMap data](screenshots/weather-page.jpg)

The recorded [inventory and ping output](screenshots/dynamic-inventory.txt), [handler verification](screenshots/ansible-handler-run.txt) and [idempotent run](screenshots/ansible-idempotence.txt) provide the corresponding Ansible results.

![Dynamic inventory and connectivity in the terminal](screenshots/dynamic-inventory-discovery.png)

![Playbook execution and handler in the terminal](screenshots/ansible-playbook-execution.png)

![Idempotent playbook run in the terminal](screenshots/ansible-idempotence.png)


```sh
cd ansible-nginx-weather
export OPENWEATHER_API_KEY="$(tr -d '\r\n' < ~/.config/weather-api-key)"
ansible-inventory -i vbox.yml --graph
ansible nginx_weather -i vbox.yml -m ping --private-key ~/.ssh/lab53_ed25519
ansible-playbook -i vbox.yml playbook.yml --private-key ~/.ssh/lab53_ed25519
```

Store the key file outside the repository with restrictive permissions (`chmod 600 ~/.config/weather-api-key`), or use a secret manager to set the environment variable without saving the value in shell history. Open `http://192.168.56.13/` from the workstation. Running the playbook again with the same API observation should produce no changes; a new observation can legitimately update the page and trigger the nginx handler.
