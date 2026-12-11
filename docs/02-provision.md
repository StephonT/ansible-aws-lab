# Module 2: Provision with amazon.aws

Stub: `playbooks/01-provision.yml`. Values are in `vars/lab.yml`.

## How the pieces fit

```
Region us-east-1
└── default VPC (172.31.0.0/16)
    └── default subnet in one AZ  ── auto-assigns a public IP
        └── EC2 instance (t3.micro, RHEL 9 AMI)
            ├── security group: 22 from YOUR_IP/32, 80 from 0.0.0.0/0
            └── key pair "ansible-lab" -> ec2-user's authorized_keys
```

## Hints, not answers

- `*_info` modules are read-only lookups; `register` them and dig into the result
  (`debug: var=...` is your friend; the return structure is in `ansible-doc`).
- Default VPC filter: `is-default: "true"` (filter values are strings).
- Red Hat publishes RHEL AMIs from owner `309956199498`. Many images match the name
  filter; sort by `creation_date` and take the last.
- `ec2_instance` is idempotent through the **Name tag** (the `name:` option). Change
  the name and you get a second instance, which is a classic way to surprise your bill.
- Tag everything with `lab_common_tags`, and give the instance `Role: web`. Module 3
  depends on those tags.
- Turn on IMDSv2 (`metadata_options: { http_tokens: required }`). It's a common
  interview question and security-audit finding.

## Check yourself

```bash
ansible-playbook playbooks/01-provision.yml       # creates things
ansible-playbook playbooks/01-provision.yml       # changed=0 (idempotent)
ssh -i ~/.ssh/ansible-lab ec2-user@PUBLIC_IP
```

Then look at what you made in the EC2 console (Instances, Security Groups, Key Pairs).
