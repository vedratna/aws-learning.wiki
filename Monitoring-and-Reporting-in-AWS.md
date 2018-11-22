There are three main monitoring and reporting services in AWS.
**AWS Cloudwatch**
**AWS CloudTrail**
**AWS Config**

##Amazon CloudWatch##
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
* In addition to monitoring AWS resources, Amazon CloudWatch can be used to monitor data produced from applications, scripts and services. A custom metric is any metric provided to Amazon CloudWatch via an agent or API.
**Way to create custom metrics**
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
* A `dimension` is a name/value pair that uniquely identifies a metric and further clarifies the metric data stored. *A metric can have upto 10 dimensions.*
** Amazon EC2 status check **
1. System status check: System status checks monitor the AWS systems required to use your instance in order to ensure that they are working properly. This checks detect problems on the hardware that an instance is using.<br>
Problems that can cause system status checks to fail:<br>
* Loss of network connectivity
* Loss of system power
* Software issues on the physical host
* Hardware issues on the physical host that impact network reachability
