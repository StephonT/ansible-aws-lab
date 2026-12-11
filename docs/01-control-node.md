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
