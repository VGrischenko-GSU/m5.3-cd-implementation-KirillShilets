# Ansible setup

The required target is an Ubuntu 22.04 VirtualBox VM named `nginx-weather-vm`, placed in the `/nginx_weather` group. It has one vCPU, 1024 MiB RAM and a 10 GiB virtual disk. Adapter 1 is NAT; adapter 2 is attached to `VirtualBox Host-Only Ethernet Adapter` with the static address `192.168.56.13/24`. The host-only network is `192.168.56.0/24` with DHCP disabled. The VM's firewall denies unsolicited inbound traffic and allows SSH port 22 and HTTP port 80 from the host-only subnet.

Create an administrative user `shilets`, authorize the control node's SSH public key and permit sudo, then install and enable OpenSSH server and VirtualBox Guest Additions. The recorded VM uses Ubuntu's `virtualbox-guest-utils` package; `virtualbox-guest-utils.service` must be active. A fresh setup can configure networking and the public key using cloud-init or manually; private SSH keys must stay on the control node.

On this Windows workstation, Ansible runs in a separate Ubuntu 22.04 WSL distribution. The verified control-node versions are Ansible Core 2.16.14 and `community.general` 9.5.0. Install Python and Ansible in WSL, then install the collection:

```sh
python3 -m pip install --user ansible-core==2.16.14
export PATH="$HOME/.local/bin:$PATH"
ansible-galaxy collection install community.general:9.5.0
ansible --version
```

The inventory plugin invokes an executable named `VBoxManage`. Since VirtualBox is installed in Windows, create the following executable wrapper at `~/.local/bin/VBoxManage` in WSL, adjusting the path if VirtualBox is installed elsewhere:

```sh
#!/bin/sh
exec '/mnt/c/Program Files/Oracle/VirtualBox/VBoxManage.exe' "$@"
```

Make it executable with `chmod 755 ~/.local/bin/VBoxManage`. Verify `VBoxManage list vms` shows the Windows host's VM. This wrapper passes the inventory plugin's commands to the real VirtualBox executable; it does not fabricate inventory data.

Copy the Ansible project into the WSL Linux filesystem, for example under `~/homework-5.3/`, so Ansible can safely load its `ansible.cfg`. Verify the SSH host key before trusting it and connect with the corresponding private key. Set the OpenWeatherMap key as `OPENWEATHER_API_KEY` in the control-node process environment; do not put it in `group_vars`, screenshots, logs or Git. A new API key may require activation before the API accepts it.

Run the commands in the project README. If the API request fails, the playbook reports a generic error without printing the secret-bearing URL. Check network connectivity, key activation and the account's access to Current Weather Data before retrying. The nginx service is validated with `nginx -t` before the restart handler executes.
