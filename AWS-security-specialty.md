# Amazon GardDuty
* It reads only CludTrail logs, VPC flow logs and AWS DNS logs
* https://docs.aws.amazon.com/guardduty/latest/ug/guardduty_finding-types-active.html

# AWS Inspector
* Four types of scan
1. CVE (Common type of Vulnerabilities and Exposure)
2. CIS Benchmarking
3. Security Best Practices
4. Network Reachability (This doesn't require Inspector Agent to be installed on EC2) 

# AWS WAF
* It can be associated with CloudFront, APIGateway and ALB only.
* You can create RuleGroup that contains multiple rules and can be used across multiple WACLs.

* Some Detail Descriptions can be read [here](https://github.com/vedratna/aws-learning/wiki/Security-in-AWS)

# AWS System Manager
# AWS CloudWatch Logs
* EC2 IAM Role policy to enable CloudWatch log agent to push logs to CloudWatch Logs. This enables CloudWatch Agent to create CloudWatch LogGroup -> LogStream and push Log events.
```
{
"Version": "2012-10-17",
"Statement": [
  {
    "Effect": "Allow",
    "Action": [
      "logs:CreateLogGroup",
      "logs:CreateLogStream",
      "logs:PutLogEvents",
      "logs:DescribeLogStreams"
    ],
    "Resource": [
      "arn:aws:logs:*:*:*"
    ]
  }
 ]
}
```
* Modify the `/etc/awslogs/awscli.conf` configuration file to include the region where you want the log group to be created
* `/etc/aws_logs/awslogs.conf` has a configuration that defines log group name, log stream name etc.

# AWS Trusted Adviser
* Business Plan gives following checks
> * Cost Optimisation
> * Performance
> * Security
> * Fault Tolerence
> * Service Limit
* Free tier has limited service only on security and performance
* Business tier can get weekly updates via email

# Flow Logs
* Flow logs can be enabled at VPC level or at Subnet level or at Network Interface level
* Format of log line of Flow logs [???]