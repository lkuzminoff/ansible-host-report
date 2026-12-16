# Ansible host report

A small pre-maintenance report for Linux hosts. Gather distribution, kernel, memory, CPU and root filesystem usage without installing packages or changing service configuration.

## Local run

Use an existing Linux environment with ansible-core and Python 3.

```sh
ansible-playbook -i inventory.ini report.yml --syntax-check
ansible-playbook -i inventory.ini report.yml --check
ansible-playbook -i inventory.ini report.yml -e warn_percent=75
```

The sample inventory targets localhost only. For a managed fleet, use a separate private inventory and limit the first run to one test host. Keep hostnames and fact output private.

## Reading the result

The default threshold is 85 percent. With 100 GiB total and 15 GiB available, the report shows WARN. This is informational and does not fail the run. Available space can exclude reserved blocks. The playbook skips zero-size mounts and reports missing root data separately.

Expected on a normal local run: no configuration changes. This is a point-in-time report, not a long-term monitoring system.
