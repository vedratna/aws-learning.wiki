* AMI - It is used to store metadata about os, installed softwares and architecture of the machine as well as reference to the snapshots of associated EBS volumes. AMIs are regional based, however you can copy AMIs from one region to another. While copying it from one region to another it also copies all the snapshots of associated EBS volumes and storage charges would be applicable accordingly.
* Placement Group
* By default limits for no. of EC2 instances per region is 20.
* Bastion Host is used to SSH/RDP ec2 instances created in private subnet. Bastion Host itself is created in public subnet.
* for gp2 every 1GB of EBS volume, 3 IOPS are provisioned. So if you want to increase IOPS performance in gp2, increase your volume. Volume increase upto 3333 Gb for gp2 can increase IOPS performance as it reaches to the limit of 10000 IOPS and after that increase in volume won't increase the IOPS performance. To increase it further migrate to io1. for io1 50 IOPS are provisioned per 1GB upto 32000 IOPS.
* AWS Fargate is a serverless compute engine for containers that works with both Amazon Elastic Container Service (ECS) and Amazon Elastic Kubernetes Service (EKS). Fargate removes the need to provision and manage servers, lets you specify and pay for resources per application, and improves security through application isolation by design. Fargate allocates the right amount of compute, eliminating the need to choose instances and scale cluster capacity. Fargate runs each task or pod in its own kernel providing the tasks and pods their own isolated compute environment.
* Static IP can be provided by Network Load Balancer one per subnet. You can place your Application Load Balancer (layer 7) behind Network Load Balancer (Layer 3) to get advantage of both
### EC2 Instance Types
* **General Purpose**: **T3**(burstable general purpose), T3a(AMD), **M5**(latest general purpose), M5a(AMD), M5n(improved network throughput), **M6g**(powered by Arm-based AWS Graviton2 processors), **A1** (Arm based workloads)
* **Compute Optimised**: **C6g**(powered by Arm-based AWS Graviton2 processors), **C5**, C5a(AMD), C5n(improved network throughput)
* **Memory Optimised**: **R6g**(powered by Arm-based AWS Graviton2 processors), **R5**, R5a(AMD), R5n(improved network throughput), **X1**, X1e, **HighMemory**(Large InMemory Database), **z1d**
* **Accelerated Optimised**: **P3** (General purpose GPU), **G4** (Graphic Intensive workload, Machine learning inferences), **Inf1** (Build from ground up for machine learning inferences), **F1**(customizable hardware acceleration with field programmable gate arrays (FPGAs).)
* **Storage Optimised**: **I3** (very hight random I/O performance), **H1**(High Disk Throughput), **D2**(High Disk Throughput)
* For an additional, low, hourly fee, customers can launch selected Amazon EC2 instances types as EBS-optimized instances. For M6g, M5, M4, C6g, C5, C4, R6g, P3, P2, G3, and D2 instances, this feature is enabled by default at no additional cost. EBS-optimized instances enable EC2 instances to fully use the IOPS provisioned on an EBS volume. EBS optimised instances will have dedicated network interface for EBS IO operation that won't be shared with other network operations.
### EBS
* EBS are durable but stored in single AZ only. Can take snapshots and store it into different AZ or region.
* EBS Volume type and size can be changed dynamically, that way it is elastic.
* **General Purpose SSD(gp2)**: Max IOPS: 16000, Max Throughput 250 MiB/S, 1GB-16TB Volume size
* **Provisioned IO SSD(io1 & io2)**: Max IOPS: 64000, Max Throughput 1000 Mib/S, 4GB-16TB Volume size
* **Throughput HDD(sc1)**: Max IOPS: 500, Max Throughput 500 MiB/S, Low storage cost, 500GB-16TB Volume size
* **Cold HDD(st1)**: Max IOPS: 250, Max Throughput 250 Mib/S, Lowest storage cost, 500GB-16TB Volume size
* RAID - Redundant Array of Independent Disk
* RAID0 - does stripping no mirroring hence no redundant data, use for high IOPS
* RAID1 - does mirroring and maintain redundant copy of data, not useful for high IOPS, used for redundancy/durability
* RAID10 - does both stripping and mirroring, can be used for both high IOPS and redundancy
* Oracle RAC is not supported by RDS. That is why you need to deploy the database in an EC2 instance and then either create a shell script to automate the backup or use the Data Lifecycle Manager to automate the process. An Oracle Real Application Clusters (RAC) One Node option provides virtualized servers on a single machine. This provides an 'always on' availability for single-instance databases for a fraction of a cost.
* Amazon Data Lifecycle Manager (DLM) for EBS Snapshots provides a simple, automated way to back up data stored on Amazon EBS volumes. You can define backup and retention schedules for EBS snapshots by creating lifecycle policies based on tags. With this feature, you no longer have to rely on custom scripts to create and manage your backups.