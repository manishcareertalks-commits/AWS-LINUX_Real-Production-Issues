# Patch 100 EC2 Instances Using AWS Systems Manager
**ManishCareerTalks | AWS & DevOps — Production Scenario Notes**

Instagram link https://www.instagram.com/manishcareertalks/?hl=en

Youtube link https://www.youtube.com/@ManishCareerTalks

## Interview scenario
You have 100 production EC2 instances that require critical OS security updates. How can you patch them without logging into each server?

<img width="670" height="668" alt="image" src="https://github.com/user-attachments/assets/eac21789-b767-4647-b241-a57b243eaaf7" />


**Solution:** AWS Systems Manager (SSM) Patch Manager. Trigger a centralized operation and control how many instances are patched concurrently.

## Architecture
```text
DevOps Engineer / AWS Console
             |
     SSM Patch Manager
             |
  Maintenance Window + Run Command
     AWS-RunPatchBaseline
             |
  Target: Environment=Production
             |
  100 EC2 instances with SSM Agent
  (up to 10 concurrently at 10% concurrency)
             |
      Patch compliance reports
```
The agent initiates outbound communication with Systems Manager and obtains patches from configured OS repositories.

## Step 1 — Prepare EC2 instances

<img width="667" height="661" alt="image" src="https://github.com/user-attachments/assets/080dadcc-a769-4a97-a4a0-0e4029fccc6e" />

- Install and start SSM Agent (often preinstalled on Amazon Linux 2023).
- Attach an EC2 IAM role through an instance profile with `AmazonSSMManagedInstanceCore`.
- Allow outbound HTTPS (443) to required SSM endpoints through internet/NAT or VPC interface endpoints (`ssm`, `ssmmessages`; `ec2messages` where applicable).
- Ensure access to OS package repositories and any required S3 resources.
- Verify all 100 instances appear online in Systems Manager managed nodes.

```bash
sudo systemctl status amazon-ssm-agent
sudo systemctl enable --now amazon-ssm-agent
aws ssm describe-instance-information
```
No inbound SSH access is required for patching.



## Step 2 — Tag instances
In the EC2 console, assign the following tags to the intended instances:

| Key | Value | Purpose |
|---|---|---|
| Environment | Production | Target the fleet |
| Patch Group | Prod-Linux | Associate a custom patch baseline |

<img width="666" height="659" alt="image" src="https://github.com/user-attachments/assets/bd28e12a-4563-425c-89ba-045f957a4321" />


Verify the target selection contains exactly the intended 100 instances. A target tag alone does not select a custom baseline.

## Step 3 — Configure a patch baseline
In Systems Manager → Patch Manager → Patch baselines, create a baseline for the relevant OS (for example, Amazon Linux 2023).
- Name: `Prod-Critical-Security`
- Classification: Security
- Severity: Critical
- Approval delay: according to organizational policy and testing requirements.
- Register the baseline with patch group `Prod-Linux`, or explicitly configure it as the default baseline for that OS if appropriate.

<img width="666" height="666" alt="image" src="https://github.com/user-attachments/assets/9b0e8fd7-47e2-4402-84d9-5b497b8b4b8b" />

Use separate OS-specific baselines for mixed Linux/Windows fleets. A baseline defines approved patches; it does not schedule installation.

## Step 4 — Schedule and execute patching
Create a Maintenance Window, register the target tag and register a Run Command task using these example settings:

| Setting | Value |
|---|---|
| Schedule | Sunday, 02:00 UTC |
| Cron | `cron(0 2 ? * SUN *)` |
| Duration / cutoff | 4 hours / 1 hour |
| SSM document | `AWS-RunPatchBaseline` |
| Operation | `Install` |
| Maximum concurrency | `10%` |
| Maximum errors | `1` |
| Reboot option | `RebootIfNeeded` |

<img width="667" height="582" alt="image" src="https://github.com/user-attachments/assets/f5f7d29a-65f5-4616-9079-1ad9a8562fff" />

Configure the maintenance window task execution permissions. Run a `Scan` first to assess missing patches without installing them.

For an immediate operation (instead of waiting for the maintenance window), use Run Command or the AWS CLI:

```bash
aws ssm send-command \
  --document-name AWS-RunPatchBaseline \
  --targets 'Key=tag:Environment,Values=Production' \
  --parameters 'Operation=Install,RebootOption=RebootIfNeeded' \
  --max-concurrency '10%' \
  --max-errors '1'
```

**Concurrency:** Up to 10 of the 100 targets execute concurrently. Slots become available as commands finish; these are not guaranteed fixed batches of 10.

**Error threshold:** With max errors set to 1, further dispatch stops when the error count exceeds 1. Already-running commands may continue.

## Step 5 — Monitor compliance

<img width="665" height="570" alt="image" src="https://github.com/user-attachments/assets/71e3dbd9-d008-440c-a1a8-a5ebada1ee6b" />

- Check Run Command or Maintenance Window execution history for success, failure and timeout.
- Review Patch Manager compliance for missing, failed or pending-reboot patches.
- Investigate failed instances and retry after remediation.
- Verify application health and run another scan as appropriate.

```bash
aws ssm list-command-invocations --command-id <command-id> --details
aws ssm describe-instance-patch-states --instance-ids <instance-id>
```
Replace placeholders with actual IDs. Compliance is evaluated against the selected baseline, not every possible vulnerability.

## Production best practices
- Test in development/staging and use a small production canary first.
- Create appropriate backups or AMIs and plan recovery before installation.
- Coordinate load balancer draining, availability zones, replicas and application health checks using orchestration where needed.
- Do not patch all replicas of a critical service simultaneously.
- Allow for reboots and verify application recovery before proceeding to the next rollout wave.
- Patch Manager does not automatically roll back patches or guarantee zero downtime.

## Quick revision
| Component | Responsibility |
|---|---|
| SSM Agent | Communicates with Systems Manager |
| IAM role | Grants managed-node permissions |
| EC2 tags | Select target instances |
| Patch baseline | Defines approved OS patches |
| Maintenance Window | Schedules execution |
| Run Command | Executes patch document |
| Patch compliance | Reports patch status |

**Interview takeaway:** One centralized patching operation can target all 100 EC2 instances, while controlled concurrency and application-aware rollout practices reduce production risk.

Official reference: https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-patch.html
