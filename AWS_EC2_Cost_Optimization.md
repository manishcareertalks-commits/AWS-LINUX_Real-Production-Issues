# AWS EC2 Cost Optimization

# Linkedin Profile   https://www.linkedin.com/in/manishpatil1994/

# Instagram link https://www.instagram.com/manishcareertalks/?hl=en

# Youtube link https://www.youtube.com/@ManishCareerTalks

## 1. Production scenario
An EC2-based application costs $300/month, including compute and associated infrastructure. Reduce total cost without compromising performance, security, availability or compliance. All dollar amounts below are illustrative, not AWS price quotes.

# NOTE -Numbers taken here are just for the example purpose


<img width="669" height="641" alt="image" src="https://github.com/user-attachments/assets/08dcff6d-1df2-4d24-9564-378e4e657aee" />


## 2. Analyze before optimizing
- **AWS Cost Explorer:** break down charges by service, usage type, region and activated cost allocation tags.
- **AWS Data Exports (CUR 2.0):** detailed billing analysis; use Athena if needed.
- **AWS Compute Optimizer:** identify rightsizing opportunities based on historical utilization.
- **CloudWatch:** review CPU, network, disk throughput, latency and peak demand; install CloudWatch Agent for guest memory metrics.
- **Trusted Advisor / Cost Optimization Hub:** identify waste and consolidate recommendations.

## 3. Compute optimization
| Strategy | Implementation / considerations |
|---|---|
| Rightsizing | Example: m5.xlarge (4 vCPU, 16 GiB) to m5.large (2 vCPU, 8 GiB). Load-test and retain headroom. |
| Newer generations | Benchmark newer instance families for price-performance. |
| Graviton | Evaluate m7g.large or other ARM64 instances; validate OS, binaries, container images and dependencies. |
| Burstable instances | T-series for suitable low average CPU workloads; account for surplus CPU credit charges. |
| Auto Scaling | Use an ALB and EC2 Auto Scaling group with target tracking or predictive scaling. Compare total cost, including ALB and minimum HA capacity. |
| Scheduling | EventBridge Scheduler with EC2 API targets, Lambda or Systems Manager Automation; Instance Scheduler on AWS for larger fleets. |

For a dev instance running 10 hours/day, five days/week, runtime falls from 168 to 50 hours/week: about 70% less On-Demand compute runtime. EBS, public IPs where retained, and existing commitments may still cost money.

## 4. Purchasing options
| Model | Suitable workload | Advertised maximum discount vs On-Demand |
|---|---|---|
| On-Demand | Uncertain or short-term usage | None |
| Compute Savings Plans | Stable spend with flexibility across eligible compute | Up to 66% |
| EC2 Instance Savings Plans | Stable instance family in a region | Up to 72% |
| Reserved Instances | Predictable EC2 usage | Up to 72% |
| Spot | Fault-tolerant batch jobs, CI workers, stateless capacity | Up to 90% |

Rightsize first, then evaluate one- or three-year commitments. Savings Plans commit to hourly spend even if usage falls. Spot can be interrupted; diversify instance pools and design for recovery. Do not add maximum discounts together. Review unused Capacity Reservations and dedicated infrastructure.

## 5. Storage, networking and observability
- **EBS:** migrate gp2 to gp3 where appropriate; tune IOPS and throughput, remove unattached volumes after checking ownership and backups. To shrink storage, migrate to a smaller volume rather than resizing in place.
- **Snapshots:** use Amazon Data Lifecycle Manager or AWS Backup retention policies; retain required recovery points. Consider snapshot archive for suitable long-term backups.
- **S3:** offload suitable static files and cold data; use lifecycle policies and appropriate storage classes.
- **VPC:** use free gateway endpoints for S3/DynamoDB to avoid NAT processing charges for eligible traffic. Compare paid interface endpoints with NAT costs. Review cross-AZ/region transfers, unused Elastic IPs and public IPv4 charges; preserve resilience.
- **CloudFront:** cache suitable content to reduce origin requests and evaluate total delivery cost.
- **CloudWatch:** tune log levels, retention, custom metrics and alarms; archive suitable logs to S3 while preserving audit requirements.

## 6. Architectural alternatives
- S3 + CloudFront: static content instead of serving everything from EC2.
- Lambda + API Gateway / EventBridge: intermittent requests or scheduled tasks, where execution limits fit.
- SQS + AWS Batch: asynchronous work with demand-based capacity; consider Spot.
- ECS + Fargate: evaluate task-based billing for containerized applications.
- ElastiCache: reduce repeated expensive processing where savings exceed cache costs.
- Review Windows/commercial licensing, Linux alternatives, regional pricing and application efficiency. Migration is not automatically cheaper; compare total cost and operational requirements.

## 7. Illustrative monthly cost comparison
| Component | Before | After |
|---|---:|---:|
| EC2 compute | $210 | $85 |
| EBS storage | $30 | $20 |
| Networking | $30 | $12 |
| Monitoring | $15 | $8 |
| Snapshots / other | $15 | $5 |
| **Total** | **$300** | **$130** |

Monthly savings: $170. Annualized savings: $2,040. Reduction: 56.7%. These are assumed outcomes, not a validated quote; scheduling and Spot are alternatives for eligible workloads, not mandatory changes to a 24/7 production server.

## 8. Continuous FinOps governance
Configure AWS Budgets and Cost Anomaly Detection, activate cost allocation tags, review Cost Optimization Hub recommendations and track cost per request or business transaction. Budgets alerts do not automatically cap spending. Validate changes with load tests, rollback plans and post-change monitoring.

## Official AWS references
- https://aws.amazon.com/ec2/pricing/
- https://aws.amazon.com/savingsplans/
- https://aws.amazon.com/compute-optimizer/
- https://aws.amazon.com/ec2/graviton/
- https://aws.amazon.com/ebs/general-purpose/
- https://aws.amazon.com/aws-cost-management/
- https://calculator.aws/

*ManishCareerTalks | Study and revision notes*
