# ansible-monitoring-deploy
Deploy Prometheus, Grafana, Alertmanager, and Node Exporter with Ansible.

## Playbooks
| Playbook | Purpose |
|----------|---------|
| `playbooks/deploy_stack.yml` | Deploy full monitoring stack |
| `playbooks/deploy_node_exporter.yml` | Deploy Node Exporter on all targets |
| `playbooks/configure_alerts.yml` | Push alerting rules to Alertmanager |

## Quick Start
```bash
cp inventory/hosts.example inventory/hosts
cp group_vars/all.example.yml group_vars/all.yml
ansible-playbook -i inventory/hosts playbooks/deploy_stack.yml
```
