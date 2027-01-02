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

## Interview questions

Try answering out loud before you open each answer.

**1. What's the difference between a region and an Availability Zone, and why does it matter for high availability?**

<details><summary>Answer</summary>

A region is a separate geographic area (us-east-1). An AZ is one or more isolated datacenters inside a region with independent power and networking. Spreading instances across AZs survives a datacenter failure; spreading across regions survives a regional outage or meets data-residency needs. Most resources (instances, subnets, AMIs) are regional or zonal, so IDs don't carry between regions.

</details>

**2. Why shouldn't you use the root account's access keys for automation?**

<details><summary>Answer</summary>

Root has unlimited access that IAM policies can't restrict, and it can close the account. Keys leak (repos, logs, laptops). Use an IAM user or, better, a role with only the permissions the automation needs, turn on MFA for root, and keep root keys deleted.

</details>

**3. What's the difference between an IAM user and an IAM role?**

<details><summary>Answer</summary>

A user is a long-lived identity with long-lived credentials (password, access keys). A role has no credentials of its own; something assumes it (an EC2 instance, a Lambda, GitHub Actions via OIDC, another account) and gets temporary credentials from STS. Roles are preferred for workloads because nothing long-lived can leak.

</details>

**4. Security group vs network ACL?**

<details><summary>Answer</summary>

Security groups attach to ENIs (instances), are stateful (return traffic allowed automatically) and only have allow rules. NACLs attach to subnets, are stateless (you must allow return traffic), support allow and deny, and are evaluated in rule-number order.

</details>

**5. How do you keep a lab or dev account from running up a bill?**

<details><summary>Answer</summary>

AWS Budgets alerts, tagging everything so you can find it, automated teardown, right-sizing, and watching the hidden costs: public IPv4 addresses, EBS volumes and snapshots left behind, NAT gateways, and license surcharges like RHEL pay-as-you-go.

</details>
