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

## Interview questions

Try answering out loud before you open each answer.

**1. How do you find the latest official RHEL 9 AMI without hardcoding an ID?**

<details><summary>Answer</summary>

ec2_ami_info with owners set to Red Hat's account (309956199498) and filters for name pattern, architecture and state, then sort by creation_date and take the last one. Hardcoded IDs go stale and differ per region.

</details>

**2. How does ec2_instance stay idempotent?**

<details><summary>Answer</summary>

It matches existing instances by the Name tag (the name option) or the filters you give it. If a match exists in the desired state it reports ok instead of launching another. Change the name between runs and you get a duplicate instance.

</details>

**3. What is IMDSv2 and why require it?**

<details><summary>Answer</summary>

Instance Metadata Service v2 requires a session token obtained with a PUT request before metadata can be read. It blocks most SSRF attacks that trick an app into fetching credentials from 169.254.169.254. Set metadata_options http_tokens: required.

</details>

**4. Why restrict SSH to your IP instead of 0.0.0.0/0? What's a better option than SSH altogether?**

<details><summary>Answer</summary>

Open SSH gets brute-forced within minutes. A /32 from your IP shrinks exposure to one source. Better still is AWS Systems Manager Session Manager: no inbound port at all, access controlled by IAM and logged.

</details>

**5. When would you look up a resource with an _info module versus create it?**

<details><summary>Answer</summary>

Look up what the playbook doesn't own (the default VPC, a shared subnet, a vendor AMI) and assert it exists. Create and tag what belongs to the project so its lifecycle, including deletion, is managed by the same code.

</details>

**6. RHEL pay-as-you-go AMI vs Cloud Access (BYOS): what changes operationally?**

<details><summary>Answer</summary>

PAYG images bill the RHEL license hourly through AWS and get updates from RHUI, so there's nothing to register. Cloud Access images use your existing Red Hat subscriptions and must be registered (community.general.redhat_subscription) to get content.

</details>
