# Module 0: AWS basics and safe setup

## Concepts, mapped to what you already know

| AWS | Think of it as |
|-----|----------------|
| **Region** (`us-east-1`) | A separate datacenter cluster. Almost everything you create lives in one region and is invisible from the others. |
| **Availability Zone** (`us-east-1a`) | An isolated building inside a region. A subnet sits in exactly one AZ. |
| **VPC** | Your private network (like a libvirt network). Every account has a **default VPC** per region, already wired to the internet. The lab uses it. |
| **Subnet** | A CIDR slice of the VPC in one AZ. Default subnets hand out public IPs automatically. |
| **Security group** | A stateful firewall attached to the instance's NIC (closer to a firewalld zone than to iptables chains). Allow rules only. |
| **AMI** | A bootable image (like a golden qcow2 / template). |
| **Key pair** | AWS stores your SSH public key and injects it into `ec2-user`'s `authorized_keys` at first boot. |
| **IAM** | Users, roles, and JSON policies that say who can call which API. Ansible modules are just API calls, so IAM controls what your playbooks can do. |
| **Tags** | Key/value labels on resources. The lab uses them the way you'd use inventory groups. |

## 1. Protect your wallet first

1. Sign in as the root user once, turn on **MFA** for root (IAM > Dashboard).
2. Billing and Cost Management > **Budgets** > Create budget > use the
   "Zero spend" or "Monthly cost" template with a small amount (e.g. $5) and your email.
3. Billing > **Free Tier** page: check what your account's free tier covers. AWS
   changed the free tier for new accounts in 2025, so trust that page over old blog posts.

What the lab costs if left running: the t3.micro, the **RHEL license surcharge**
(Red Hat pay-as-you-go images bill a few cents an hour on top), a **public IPv4
address** (AWS bills every public IPv4 hourly), and EBS storage for volumes and
AMI snapshots. Pennies per session, real money if forgotten. Teardown fixes all of it.

## 2. Create an IAM user for Ansible (never use root keys)

IAM > Users > Create user:

- Name: `ansible-lab`
- No console access
- Permissions: attach policy **AmazonEC2FullAccess** (enough for Modules 2 to 6).
  For Module 7 you'll also need IAM permissions. Either attach **IAMFullAccess** to
  this user temporarily, or run that one playbook with an admin profile.
- Then open the user > Security credentials > **Create access key** > "Command Line Interface".

## 3. Configure the AWS CLI profile (on your machine, not in chat)

```bash
# RHEL/Fedora: sudo dnf install awscli2   (or the bundled installer from AWS docs)
aws configure --profile ansible-lab
#   AWS Access Key ID:     <paste here, in your terminal only>
#   AWS Secret Access Key: <paste here>
#   Default region name:   us-east-1
#   Default output format: json

export AWS_PROFILE=ansible-lab          # boto3 and the amazon.aws modules read this
aws sts get-caller-identity             # should show .../user/ansible-lab
```

The keys land in `~/.aws/credentials` with mode 600. Never put them in the repo,
vars files, or chat.

**Done when:** `aws sts get-caller-identity` shows the `ansible-lab` user.
