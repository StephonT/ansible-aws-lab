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

## Interview questions

Try answering out loud before you open each answer.

**1. What is a golden image and why bake one instead of configuring at boot?**

<details><summary>Answer</summary>

A pre-configured AMI with packages and settings already applied. Instances launch faster and identically, with fewer runtime dependencies (no package repos needed at boot), which is ideal for autoscaling. The trade-off is an image pipeline to rebuild for patches.

</details>

**2. What does an AMI consist of, and what do you pay for?**

<details><summary>Answer</summary>

Metadata plus one or more EBS snapshots of the volumes. You pay for snapshot storage per GB-month. Deregistering an AMI doesn't delete its snapshots, so clean both up.

</details>

**3. What does no_reboot control when creating an AMI?**

<details><summary>Answer</summary>

With no_reboot: false AWS stops the instance briefly so the filesystem is consistent. With true it snapshots a running disk, which is faster but risks an inconsistent image.

</details>

**4. How would you share an AMI with another account or region?**

<details><summary>Answer</summary>

Add launch permissions for the account ID (ec2_ami launch_permissions) and share the underlying snapshot/KMS key if encrypted. For another region, copy it (community.aws.ec2_ami_copy), since AMIs are regional.

</details>

**5. Ansible-baked AMI versus Packer?**

<details><summary>Answer</summary>

Packer is purpose-built: it launches a temp instance, runs provisioners (often Ansible), creates the AMI and cleans up. Doing it in Ansible directly is fine for simple cases; Packer gives repeatable image builds with less custom cleanup logic.

</details>
