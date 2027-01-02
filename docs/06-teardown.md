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

## Interview questions

Try answering out loud before you open each answer.

**1. Why does teardown order matter in AWS?**

<details><summary>Answer</summary>

Resources have dependencies. A security group can't be deleted while an ENI uses it, a VPC can't go while subnets exist, and snapshots can remain after AMIs are deregistered. Delete in reverse dependency order and wait for terminations to finish.

</details>

**2. Why find resources by tag rather than by saved IDs?**

<details><summary>Answer</summary>

Tags survive partial failures and reruns. A teardown that searches tag:Project finds everything even if the provision playbook crashed halfway or was run from another machine.

</details>

**3. How would you find orphaned resources costing money?**

<details><summary>Answer</summary>

Cost Explorer grouped by tag or service, Tag Editor or Resource Groups searches, AWS Config, and checks for unattached EBS volumes, old snapshots, unused Elastic IPs and public IPv4 addresses.

</details>

**4. What's termination protection and when would you use it?**

<details><summary>Answer</summary>

An instance attribute that blocks TerminateInstances until turned off. Use it on production hosts so an accidental teardown or a bad filter can't delete them.

</details>

**5. How do you prove a teardown worked?**

<details><summary>Answer</summary>

Follow it with _info queries for the same tags and assert that nothing is left, and run it a second time to confirm it reports no changes.

</details>
