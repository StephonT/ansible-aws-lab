# Module 3: aws_ec2 dynamic inventory

Stub: `inventory/aws_ec2.yml` (`ansible.cfg` already uses it as the default inventory).

Static inventories break in the cloud because IPs change on every stop and start.
The `aws_ec2` plugin calls `DescribeInstances` each run and builds hosts and groups
from what exists right now.

## Options you'll use

| Option | Purpose |
|--------|---------|
| `regions` | Which regions to query (each one is an API call) |
| `filters` | Server-side filters, same names as `aws ec2 describe-instances --filters` (`instance-state-name`, `tag:Project`) |
| `hostnames` | What the inventory name is; `tag:Name` gives readable names |
| `compose` | Set hostvars with Jinja; you need `ansible_host` = the public IP |
| `keyed_groups` | Build groups from any hostvar, e.g. `tags.Role` with prefix `role` gives `role_web` |

Every instance attribute becomes a hostvar (`instance_id`, `instance_type`,
`placement.availability_zone`, `tags`, ...). Module 4's template uses them.

## Check yourself

```bash
ansible-inventory --graph                # @role_web: ansible-lab-web01
ansible-inventory --host ansible-lab-web01 | less
ansible role_web -m ping
```

Stretch: add `keyed_groups` for AZ and instance type, and set `cache: true`.
