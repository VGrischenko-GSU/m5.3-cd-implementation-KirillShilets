# Verification

The VM and control node were prepared on Docker Desktop/Windows with a separate Ubuntu WSL distribution. VirtualBox Guest Additions reported the host-only address as `192.168.56.13`. The dynamic inventory graph showed the `nginx_weather` group containing `nginx-weather-vm`, and an Ansible ping returned `pong`. The VM firewall allowed SSH and HTTP from `192.168.56.0/24` and denied other inbound traffic by default.

The playbook was exercised against an explicitly local fixture to check the nginx configuration, page template and handler. The first fixture run completed with changes; a second run with the same observation completed with `changed=0`, and the nginx restart handler did not run. Fixture data was removed after the test. This is a functional test only; it is not evidence that the OpenWeatherMap API has returned live data.

The newly registered OpenWeatherMap key initially returned HTTP 401 while awaiting activation. After activation, a real OpenWeatherMap request succeeded and the weather page was accessible from the workstation at `http://192.168.56.13/`. The page showed Gomel, temperature, description, humidity, wind speed and observation/retrieval timestamps.

A separate negative test used an invalid placeholder key. The request failed with a generic troubleshooting message and without printing the key or request URL. The previously rendered weather page remained available afterwards.

To verify the handler, a temporary marker was appended to the rendered page, then the real playbook was run again. It restored the page, validated the nginx configuration and restarted nginx; the run completed with `changed=2`, `failed=0`. An immediate second run with the same observation completed with `changed=0`, `failed=0`, and did not invoke the restart handler. The real output is preserved in `screenshots/ansible-handler-run.txt` and `screenshots/ansible-idempotence.txt`; dynamic discovery and ping output are in `screenshots/dynamic-inventory.txt`.

The screenshots show the VirtualBox group and live weather page, along with actual terminal runs for dynamic inventory, connectivity, the handler and the unchanged second playbook run. The recorded text output is also included.
