# VirtualBox dynamic inventory

The `vbox.yml` inventory source uses `community.general.virtualbox` and queries running VMs on the local VirtualBox installation. The VM belongs to `/nginx_weather`; Ansible normalizes this to the `nginx_weather` group used by `hosts:` in the playbook. Running-only discovery can include other running VirtualBox VMs, but the play targets only this group. Do not put unrelated VMs in it.

The VM has NAT as its first adapter and host-only networking as its second. The plugin's `network_info_path` points to `/VirtualBox/GuestInfo/Net/1/V4/IP`, so the `ansible_host` value comes from Guest Additions rather than a hardcoded inventory address. Adapter order and Guest Additions' network indexes should be checked when recreating the VM.

```sh
VBoxManage list runningvms
VBoxManage guestproperty get nginx-weather-vm /VirtualBox/GuestInfo/Net/1/V4/IP
ansible-inventory -i vbox.yml --graph
ansible-inventory -i vbox.yml --host nginx-weather-vm
ansible nginx_weather -i vbox.yml -m ping --private-key ~/.ssh/lab53_ed25519
```

The expected inventory graph contains `nginx-weather-vm` in `nginx_weather`, and the host's discovered address is `192.168.56.13`. The ping command must return `pong`. If the IP is missing, verify that the VM is running, both network interfaces are up, and `virtualbox-guest-utils` is active. The SSH public key and host key must be configured separately from inventory discovery.
