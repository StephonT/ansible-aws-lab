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

## Interview questions

Try answering out loud before you open each answer.

**1. Why use a dynamic inventory in the cloud instead of a static file?**

<details><summary>Answer</summary>

Instances are replaced, scaled and re-IP'd constantly. The aws_ec2 plugin queries the EC2 API on every run, so the inventory always matches reality and you target roles via tags rather than maintaining IP lists.

</details>

**2. Explain keyed_groups versus groups in the aws_ec2 plugin.**

<details><summary>Answer</summary>

keyed_groups creates one group per value of a key automatically (tags.Role: web gives role_web). groups creates a group you name explicitly, with a Jinja condition deciding membership (webservers: "tags.Role == 'web'"). Both come from Ansible's constructed inventory feature.

</details>

**3. What does compose do? Give an example.**

<details><summary>Answer</summary>

It sets host variables from Jinja expressions over each host's data, for example ansible_host: public_ip_address (or private_ip_address when running from inside the VPC), or ansible_user based on an OS tag.

</details>

**4. Your dynamic inventory returns no hosts. How do you troubleshoot?**

<details><summary>Answer</summary>

Run ansible-inventory --graph -vvv and read the first error. Check credentials (AWS_PROFILE, aws sts get-caller-identity), the region list, the file name ending in aws_ec2.yml, that the plugin is enabled, and the filters (state, tag values and their case).

</details>

**5. How would you make the inventory work across multiple AWS accounts?**

<details><summary>Answer</summary>

Use iam_role_arn in the plugin config to assume a role in the target account, or one inventory file per account/profile in an inventory directory. Ansible merges every source in the directory.

</details>
