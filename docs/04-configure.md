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

## Interview questions

Try answering out loud before you open each answer.

**1. Security group and firewalld are both firewalls. Why run both?**

<details><summary>Answer</summary>

Defense in depth. The security group filters at the AWS network layer before traffic reaches the instance; firewalld protects the host if the SG is misconfigured, or from other hosts inside the VPC. Many compliance baselines (STIG, CIS) require a host firewall regardless.

</details>

**2. How does SELinux affect serving web content, and how do you handle it in Ansible?**

<details><summary>Answer</summary>

Files httpd serves need the httpd_sys_content_t type. Set setype in template/copy, use community.general.sefcontext plus restorecon for custom paths, and ansible.posix.seboolean for behaviors like httpd_can_network_connect. Keep SELinux enforcing rather than disabling it.

</details>

**3. Where do instance details like instance_id and availability zone come from in your template?**

<details><summary>Answer</summary>

The aws_ec2 inventory plugin exposes every attribute from DescribeInstances as hostvars, so the role can use them without calling AWS or the metadata service.

</details>

**4. Handlers versus just restarting the service in a task?**

<details><summary>Answer</summary>

A handler runs only when a notifying task reports changed, and once at the end of the play even if notified several times. That avoids needless restarts and keeps runs idempotent.

</details>

**5. How would you test a role before it touches a real instance?**

<details><summary>Answer</summary>

ansible-lint, --syntax-check, --check --diff, and Molecule with a container or VM driver to converge and verify the role, all run in CI.

</details>
