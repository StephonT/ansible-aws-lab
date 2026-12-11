# Module 5: Bake an AMI

Stub: `playbooks/03-bake-ami.yml`.

A "golden image" means configuring once, snapshotting, and launching identical
copies fast. An AMI is a pointer to one or more **EBS snapshots**, and the
snapshots are what you pay for (per GB-month).

Hints:

- find the instance with `ec2_instance_info` and tag filters; `assert` exactly one
- `ec2_ami` with `instance_id`, a unique `name` (try `now(utc=true, fmt='%Y%m%d-%H%M')`),
  `wait: true` and a long `wait_timeout` (images take minutes)
- `no_reboot: false` gives a consistent filesystem but reboots the instance
- tag it `Project=ansible-lab` or teardown won't find it

Stretch: change `01-provision.yml` so it can launch from your newest lab AMI
instead of the Red Hat one, and see how much faster Module 4 runs.
