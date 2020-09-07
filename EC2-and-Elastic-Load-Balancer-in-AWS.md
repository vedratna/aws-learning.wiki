* AMI - It is used to store metadata about os, installed softwares and architecture of the machine as well as reference to the snapshots of associated EBS volumes. AMIs are regional based, however you can copy AMIs from one region to another. While copying it from one region to another it also copies all the snapshots of associated EBS volumes and storage charges would be applicable accordingly.
* Placement Group
* By default limits for no. of EC2 instances per region is 20.
* Bastion Host is used to SSH/RDP ec2 instances created in private subnet. Bastion Host itself is created in public subnet.
* EBS SSD Volumes:
1. gp2: General Purpose SSD (support at max 10000 IOPS and min 100 IOPS)
2. io1: Provisioned IOPS (support at max 32000 IOPS)
* for gp2 every 1GB of EBS volume, 3 IOPS are provisioned. So if you want to increase IOPS performance in gp2, increase your volume. Volume increase upto 3333 Gb for gp2 can increase IOPS performance as it reaches to the limit of 10000 IOPS and after that increase in volume won't increase the IOPS performance. To increase it further migrate to io1. for io1 50 IOPS are provisioned per 1GB upto 32000 IOPS.
* Static IP can be provided by Network Load Balancer one per subnet. You can place your Application Load Balancer (layer 7) behind Network Load Balancer (Layer 3) to get advantage of both
### EC2 Instance Types
* **General Purpose**: **T3**(burstable general purpose), T3a(AMD), **M5**(latest general purpose), M5a(AMD), M5n(improved network throughput), **M6g**(powered by Arm-based AWS Graviton2 processors), **A1** (Arm based workloads)
* **Compute Optimised**: **C6g**(powered by Arm-based AWS Graviton2 processors), **C5**, C5a(AMD), C5n(improved network throughput)
* **Memory Optimised**: **R6g**(powered by Arm-based AWS Graviton2 processors), **R5**, R5a(AMD), R5n(improved network throughput), **X1**, X1e, **HighMemory**(Large InMemory Database), **z1d**
* **Accelerated Optimised**: **P3** (General purpose GPU), **G4** (Graphic Intensive workload, Machine learning inferences), **Inf1** (Build from ground up for machine learning inferences), **F1**(customizable hardware acceleration with field programmable gate arrays (FPGAs).)
* **Storage Optimised**: **I3** (very hight random I/O performance), **H1**(High Disk Throughput), **D2**(High Disk Throughput)