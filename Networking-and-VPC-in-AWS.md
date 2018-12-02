## VPC
* On creation of any custom VPC; Route table, Network Access Control List (ACL) and Security Group is created by default.
* Subnet can be associated to only one Network ACL. However one Network ACL can have multiple subnets associated with it.
* Network ACL and Security Group can be deployed inside VPC, they can not span across multiple VPC.
* Default Network ACL created during VPC creation allows all inbound and outbound traffic by default. But Custom Network ACL denies all inbound and outbound traffic by default.
* Internet facing Application Load Balancer needs at least two public subnets.
* VPC Flow Logs is a feature that enables you to capture information about all ip traffic going to and from your all network interfaces within the specified VPC. 
* VPC Flow Logs data is stored using Amazon Cloudwatch Logs. Once you create your Flow Logs, data can be retrieved and read in Amazon Cloudwatch Logs.
* You can not create Flow Logs for the VPC that peered with your VPC until that VPC is from the same Account of your current VPC.
* You can not tag the Flow Logs.
* Once Flow Logs is created, you can not change it's configuration. For example you can't associate different IAM role after creation.
* VPC Flow Logs doesn't record following ip traffics.
1. Traffic generated when your instances sends request to Amazon DNS server. If you have your own DNS server then all request would be recorded.
1. Traffic from Windows Instances for Windows License Activation.
1. DHCP traffic.
1. Traffic to and from 169.254.169.254 for instance metadata.
1. Traffic to reserved ip addresses for default VPC router.
* VPC endpoints for s3 is used to access s3 internally from private subnet within the same region. Ec2 instance created in private subnet with custom route to VPC endpoints and appropriate role attached, is capable of accessing s3 within the same region, but s3 command needs --region to be specified explicitly. For example `aws s3 ls` times out but `aws s3 ls --region ap-south-1` works.