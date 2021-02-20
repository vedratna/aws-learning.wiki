There are three main monitoring and reporting services in AWS. <br>
**AWS Cloudwatch** <br>
**AWS CloudTrail** <br>
**AWS Config**

## Amazon CloudWatch
It is basically used for performance monitoring. Amazon CloudWatch is a service that monitors the health and status of AWS resources in real time. It provides system wide visibility into resource utilization, application performance and operational health by tracking, measuring, reporting, alerting and reacting to events that occur in an environment.
It is accessible through following methods:
1. Amazon CloudWatch console : https://console.aws.amazon.com/cloudwatch/
1. The AWS CLI
1. The Amazon CloudWatch API
1. AWS SDKs
Two types of Amazon Monitoring Metrics
**Basic Monitoring**: Minimum period is 5 mins that is 300 secs
**Detail Monitoring**: Minimum period is 1 min that is 60 secs
* Basic monitoring metrics for Amazon EC2 instances are available at no additional charges
* All metrics for Amazon EBS volumes, Elastic Load Balancing load balancers and Amazon RDS DB instances are available at no additional charges.
* Metrics exist only in the AWS Region in which they are created
* In addition to monitoring AWS resources, Amazon CloudWatch can be used to monitor data produced from applications, scripts and services. A custom metric is any metric provided to Amazon CloudWatch via an agent or API.<br>

<br>**Way to create custom metrics** <br>
1. The `PutMetricData` API
1. AWS-provided sample monitoring scripts for Windows and Linux
1. The Amazon CloudWatch collectd plugin
1. Applications and tools offered by AWS Partner Network (APN) partners.

* One minute data points are available for 15 days
* Five minutes data points are available for 63 days
* One hour data points are available for 455 days
* If metrics need to be available for longer than those periods, they can be archived using the `GetMetricsStatistics` API call.
* A `namespace` is a container for a collection of Amazon CloudWatch metrics. Each namespace is isolated from other namespace. 
* The `AWS/` namespace is reserved and cannot be used by customers.
* Some examples of AWS product namespaces are `AWS/AutoScaling`, `AWS/EC2`, `AWS/EBS`, `AWS/ELB` and `AWS/ApplicationELB`.
* A `dimension` is a name/value pair that uniquely identifies a metric and further clarifies the metric data stored. *A metric can have upto 10 dimensions.* <br>

<br>**Amazon EC2 status check** <br>
1. System status check: System status checks monitor the AWS systems required to use your instance in order to ensure that they are working properly. This checks detect problems on the hardware that an instance is using.<br>
**Problems that can cause system status checks to fail:**<br>
* Loss of network connectivity
* Loss of system power
* Software issues on the physical host
* Hardware issues on the physical host that impact network reachability
2. Instance status check: Instance status checks monitor the software and network configuration of individual instances.<br>
**Problems that can cause instance status checks to fail:**<br>
* Failed system status checks
* Incorrect networking or startup configuration
* Exhausted memory
* Corrupted file system
* Incompatible kernel

* To view the status check for running Amazon EC2 instances, use the `describe-instances-status` AWS CLI command
* To view the status of all instances:
```
aws ec2 describe-instance-status
```
* To get the status of all instances with an instance status of `impaired`
```
aws ec2 describe-instances-status --filters Name=instance-status .status, Values=impaired
```
* To get the status of a single instance
```
aws ec2 describe-instances-status --instance-ids [Instance ID]
```
* Amazon CloudWatch Alarm can trigger EC2 action (recover, reboot, stop, start or terminate), trigger Autoscaling EC2 action or SNS notification only. It can not trigger any lambda event or anything else directly. 
* Amazon CloudWatch has no specific resources that can be controlled. As a result, there are no Amazon Resource Names(ARNs) to us in IAM policy. Hence it is not possible to us IAM role with the Amazon CloudWatch command-line tools.

* For following services free metrics are available with detailed monitoring (one min frequency) without any additional charges
1. Auto Scaling Groups
1. Elastic Load Balancing
1. Amazon Route 53 health checks
1. Amazon EBS IOPS volumes
1. Amazon EBS General purpose volumes
1. Amazon CloudFront
1. Amazon ElasticCache nodes
1. Amazon RDS DB instances
1. Amazon Redshift
1. Amazon OpsWorks
1. Amazon CloudWatch Logs

<br>**Amazon EBS Volume statuses:**<br>
1. *OK* means everything is fine
1. *Warning* means volume is Degraded or Severely Degraded
1. *Impaired* means volume has either Stalled or is Not Available.
1. *Insufficient Data* means insufficient data to determine the status.

<br>**What to monitor for Amazon ElasticCache(Memcached and Redis):**<br>
1. CPUUtilization
1. SwapUsage
1. Evictions
1. ConcurrentConnections

<br>**Some Common Metrics Used for Monitoring**<br>
1. VolumeQueueLength
1. DatabaseConnections
1. DiskQueueDepth
1. FreeStorageSpace
1. ReplicaLag
1. ReadIOPS
1. WriteIOPS
1. ReadLatency
1. WriteLatency
1. SurgeQueueLength
1. SpilloverCount

## AWS CloudTrail
AWS cloudTrail is a service that enables governance, compliance, operational auditing and risk auditing of an AWS account. With AWS CloudTrail, it is possible to log, continuously monitor and retain events related to API calls across an AWS infrastructure.<br>
<br>**There are two types of trails**<br>
1. Trails that apply to All Regions
1. Trails that apply to One Regions

* AWS CloudTrail supports five trails per region
* By default log files are encrypted using Amazon S3 Server-Side Encryption(SSE).
* Log files are written in json format
* Log file name is in format `bucket/prefix/AWSLogs/AccountID/CloudTrail/region/YYYY/MM/DD/file_name.json.gz`

## AWS Config
AWS Config is a fully managed service that provides AWS resource inventory, configuration history and configuration change notifications to enable security and governance. AWS Config can discover existing AWS resource, export a complete inventory of AWS resources with all configuration details and determine how a resource was configured at any point in time.
* Customer can create upto 50 AWS Config rules in an AWS account by default. This is a soft limit and it can be increased by contacting AWS support.
* Rules can be set up as change-triggered rule or as a periodic rule

## Resources to Review
* https://status.aws.amazon.com/
* https://aws.amazon.com/cloudwatch/
* https://docs.aws.amazon.com/AmazonCloudWatch/latest/events/WhatIsCloudWatchEvents.html
* https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html
* https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/billing-reports.html
* https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/ce-what-is.html
* https://docs.aws.amazon.com/awssupport/latest/user/trustedadvisor.html
* https://aws.amazon.com/config/
* https://aws.amazon.com/blogs/aws/new-cloudwatch-plugin-for-collectd/
* http://d0.awsstatic.com/whitepapers/architecture/AWS_Well-Architected_Framework.pdf
* https://docs.aws.amazon.com/elasticloadbalancing/latest/classic/ts-elb-http-errors.html
* https://d0.awsstatic.com/whitepapers/aws-security-at-scale-logging-in-aws.pdf
* https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_Events.html