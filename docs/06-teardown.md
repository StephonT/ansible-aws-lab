# Module 6: Teardown

Stub: `playbooks/99-teardown.yml`. Run it at the end of every session.

Dependency order matters (AWS refuses to delete things still in use):

1. instances (wait until terminated, so the security group is free)
2. AMIs, with `delete_snapshot: true`. **Deregistering an AMI alone leaves the
   snapshots billing you.**
3. security group
4. key pair (only the AWS copy; your `~/.ssh/ansible-lab` stays)

Find things by tag (`tag:Project`), not by remembered IDs. That's what makes
teardown safe to run even after a half-failed provision.

## Check yourself

```bash
ansible-playbook playbooks/99-teardown.yml
ansible-playbook playbooks/99-teardown.yml   # second run: changed=0
ansible-inventory --graph                     # role_web is gone
```

Also check EC2 > Snapshots in the console: nothing tagged ansible-lab should remain.
