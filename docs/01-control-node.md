# Module 1: Control node

```bash
cd ansible-aws-lab
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt                 # ansible-core, linters, boto3/botocore
ansible-galaxy collection install -r requirements.yml
ansible-galaxy collection list | grep -E 'amazon.aws|community.aws'
```

Why boto3? Every `amazon.aws` module is Python running **on the control node**
(`connection: local`) that calls the AWS API through boto3. No SSH is involved
until Module 4.

`amazon.aws` holds the supported core modules (EC2, VPC, S3, IAM, the inventory
plugin). `community.aws` holds the long tail (ELB, RDS extras, SSM, and so on).

Create the lab SSH key; the provision playbook uploads its public half:

```bash
ssh-keygen -t ed25519 -f ~/.ssh/ansible-lab -C ansible-lab -N ''
```

`ansible.cfg` already points `private_key_file` at it and sets `remote_user = ec2-user`
(the default user on RHEL AMIs).

**Done when:** `ansible localhost -m amazon.aws.aws_caller_info` returns your account ID.

## Interview questions

Try answering out loud before you open each answer.

**1. Where do amazon.aws modules actually execute, and why?**

<details><summary>Answer</summary>

On the control node (hosts: localhost, connection: local). They're Python that calls the AWS API through boto3/botocore. There's no target server to SSH into when you're creating the server, so Ansible acts as an API client, the same as the AWS CLI.

</details>

**2. How does boto3 find credentials? Name a few sources in order.**

<details><summary>Answer</summary>

Explicit parameters, environment variables (AWS_ACCESS_KEY_ID, AWS_PROFILE and so on), the shared credentials/config files (~/.aws/credentials, ~/.aws/config), container credentials, then the EC2 instance metadata (instance profile role). Understanding this chain is how you avoid ever putting keys in playbooks.

</details>

**3. Why use a Python virtual environment for the control node?**

<details><summary>Answer</summary>

It isolates ansible-core, boto3 and linters from the system Python (which RHEL's own tools depend on), pins versions per project, and makes the setup reproducible from requirements.txt, the same way CI builds it.

</details>

**4. What's the difference between ansible-core, the ansible package and a collection?**

<details><summary>Answer</summary>

ansible-core is the engine plus ansible.builtin. The 'ansible' pip package is ansible-core plus a curated set of collections. Collections (amazon.aws, community.general) are versioned bundles of modules, plugins and roles installed with ansible-galaxy and pinned in requirements.yml.

</details>

**5. How would you keep AWS credentials out of a Git repo?**

<details><summary>Answer</summary>

Use a named profile or environment variables locally, OIDC roles in CI, Ansible Vault or a secrets manager for anything that must be stored, a .gitignore for key files, and ideally a pre-commit secret scanner. Never put keys in vars files.

</details>
