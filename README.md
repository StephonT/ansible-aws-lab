# ansible-aws-lab

A hands-on lab for driving AWS with Ansible: the `amazon.aws` collection, the
`aws_ec2` dynamic inventory plugin, and CI/CD with GitHub Actions.

**You write the playbooks.** Each file in `playbooks/` and `inventory/` is a stub
that states the goal and the modules to look up. The guides in `docs/` explain the
AWS side. Push your work and ask for a review whenever you want.

## Modules

| # | Guide | You build | Main modules |
|---|-------|-----------|--------------|
| 0 | [AWS basics and safe setup](docs/00-aws-setup.md) | Budget alert, IAM user, CLI profile | (console + AWS CLI) |
| 1 | [Control node](docs/01-control-node.md) | venv, collections | `ansible-galaxy` |
| 2 | [Provision](docs/02-provision.md) | `playbooks/01-provision.yml` | `ec2_vpc_net_info`, `ec2_ami_info`, `ec2_key`, `ec2_security_group`, `ec2_instance` |
| 3 | [Dynamic inventory](docs/03-dynamic-inventory.md) | `inventory/aws_ec2.yml` | `aws_ec2` inventory plugin |
| 4 | [Configure](docs/04-configure.md) | `roles/webserver`, `playbooks/02-configure.yml` | `dnf`, `firewalld`, `selinux`, `template` |
| 5 | [Bake an AMI](docs/05-bake-ami.md) | `playbooks/03-bake-ami.yml` | `ec2_instance_info`, `ec2_ami` |
| 6 | [Teardown](docs/06-teardown.md) | `playbooks/99-teardown.yml` | `ec2_instance`, `ec2_ami`, `ec2_security_group`, `ec2_key` |
| 7 | [CI/CD](docs/07-cicd.md) | `.github/workflows/deploy.yml` | GitHub Actions, OIDC, `iam_role` |

## Interview prep

Every guide in `docs/` ends with **Interview questions**, with the answers hidden in a click-to-expand block. Answer out loud first, then check.

## CI

`.github/workflows/ci.yml` runs on every push and PR: `yamllint`, `ansible-lint`
(production profile), and `ansible-playbook --syntax-check` on every playbook.
Keep it green as you go. Run the same checks locally before pushing:

```bash
yamllint . && ansible-lint && for pb in playbooks/*.yml; do ansible-playbook -i localhost, --syntax-check "$pb"; done
```

## Cost rules

- Run `playbooks/99-teardown.yml` at the end of every session.
- Everything the lab creates is tagged `Project=ansible-lab`. If in doubt, search
  for that tag in the EC2 console.
- Never commit AWS keys or `.pem` files. `.gitignore` blocks `*.pem`.
