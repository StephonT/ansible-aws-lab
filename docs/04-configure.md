# Module 4: Configure with a role

Stub: `playbooks/02-configure.yml`. This is RHCSA ground; the new part is that
targets come from tags, not IPs.

```bash
ansible-galaxy role init roles/webserver
```

Role requirements:

- install `httpd` and `firewalld` (RHEL AMIs don't run firewalld by default; the
  security group is the outer firewall, firewalld is the inner one)
- `ansible.posix.firewalld`: allow `http`, permanent + immediate
- `ansible.posix.selinux`: keep `enforcing`
- template `index.html` showing `inventory_hostname`, `instance_id`, and
  `placement.availability_zone`, which come straight from the inventory plugin
- httpd started and enabled

`ansible-lint` production profile will want FQCNs, named tasks, and explicit
file modes. CI enforces it.

## Check yourself

```bash
ansible-playbook playbooks/02-configure.yml
curl http://PUBLIC_IP/
```

Stretch: a `playbooks/site.yml` that imports 01 and 02, with a
`meta: refresh_inventory` between them so the new instance appears without a re-run.
