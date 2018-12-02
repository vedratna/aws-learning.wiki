## VPC
* On creation of any custom VPC; Route table, Network Access Control List (ACL) and Security Group is created by default.
* Subnet can be associated to only one Network ACL. However one Network ACL can have multiple subnets associated with it.
* Network ACL and Security Group can be deployed inside VPC, they can not span across multiple VPC.
* Default Network ACL created during VPC creation allows all inbound and outbound traffic by default. But Custom Network ACL denies all inbound and outbound traffic by default.
* Internet facing Application Load Balancer needs at least two public subnets.