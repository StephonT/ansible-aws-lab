# Module 7: CI/CD with GitHub Actions

You already have **CI**: `.github/workflows/ci.yml` lints and syntax-checks every push.
Now add **CD**: a workflow you trigger by hand that runs your playbooks against AWS.

## The key idea: OIDC instead of stored keys

Storing AWS access keys in GitHub secrets works but is the pattern auditors flag.
Instead:

1. AWS trusts GitHub's OIDC identity provider (`token.actions.githubusercontent.com`).
2. An IAM **role** says: "a job from repo `YOU/ansible-aws-lab`, environment `aws-lab`,
   may assume me."
3. The workflow requests a short-lived token, and `aws-actions/configure-aws-credentials`
   exchanges it for temporary credentials that last about an hour.

No long-lived secret exists anywhere.

## Steps

1. Create the OIDC provider (one time per account; use an admin-capable profile):
   ```bash
   aws iam create-open-id-connect-provider \
     --url https://token.actions.githubusercontent.com \
     --client-id-list sts.amazonaws.com
   ```
2. **Exercise:** write `playbooks/00-bootstrap-github-oidc.yml` that uses
   `amazon.aws.aws_caller_info` (account ID) and `amazon.aws.iam_role` to create role
   `ansible-lab-github-actions` with:
   - a trust policy (`assume_role_policy_document`) allowing
     `sts:AssumeRoleWithWebIdentity` from that provider, with conditions
     `aud = sts.amazonaws.com` and `sub = repo:YOU/ansible-aws-lab:environment:aws-lab`
   - managed policy `arn:aws:iam::aws:policy/AmazonEC2FullAccess`
3. In GitHub: Settings > Environments > New environment **`aws-lab`** (add yourself as
   a required reviewer for a real approval gate). Then Settings > Secrets and
   variables > Actions:
   - variable `AWS_ROLE_ARN` = the role ARN
   - secret `LAB_SSH_PRIVATE_KEY` = contents of `~/.ssh/ansible-lab` (the runner needs
     it to SSH to the instance)
4. **Exercise:** write `.github/workflows/deploy.yml`:
   - `workflow_dispatch` with a choice input: `deploy`, `bake-ami`, `teardown`
   - reuse `ci.yml` as a first job (`uses: ./.github/workflows/ci.yml`; it already
     has `workflow_call`)
   - a job with `environment: aws-lab` and `permissions: id-token: write`
   - steps: checkout, setup-python, install requirements and collections,
     `aws-actions/configure-aws-credentials@v6` with `role-to-assume`, write the SSH
     key, run the playbook for the chosen action

Gotcha: the provision playbook allows SSH from the IP that runs it. When the runner
deploys, *its* IP replaces yours in the security group. Think about how you'd handle
that (hint: `lab_extra_ssh_cidrs`, or skip SSH entirely with SSM).

## Interview questions

Try answering out loud before you open each answer.

**1. Why is OIDC better than storing AWS access keys in GitHub secrets?**

<details><summary>Answer</summary>

No long-lived secret exists. GitHub issues a short-lived signed token per job, AWS STS exchanges it for temporary credentials, and the role's trust policy restricts which repo, branch or environment may assume it. Nothing useful can leak or needs rotating.

</details>

**2. What does the sub condition in the trust policy do?**

<details><summary>Answer</summary>

It pins which workflow identity may assume the role, for example repo:owner/ansible-aws-lab:environment:aws-lab. Without it, any GitHub repository could assume your role.

</details>

**3. CI versus CD in this project?**

<details><summary>Answer</summary>

CI runs on every push and PR: yamllint, ansible-lint and syntax checks, with no AWS access. CD is the gated deploy workflow that assumes the AWS role and runs the playbooks against real infrastructure.

</details>

**4. How would you add an approval gate before deploying?**

<details><summary>Answer</summary>

A GitHub environment (aws-lab) with required reviewers. The deploy job references the environment, so it waits for approval, and the OIDC sub claim includes the environment, so the AWS role only trusts approved runs.

</details>

**5. How would you run this same automation in Ansible Automation Platform instead?**

<details><summary>Answer</summary>

Store the project in AAP from Git, use the AWS credential type (or an assumed role), an inventory source for aws_ec2, job templates for provision/configure/teardown, and a workflow template to chain them with approvals and RBAC.

</details>
