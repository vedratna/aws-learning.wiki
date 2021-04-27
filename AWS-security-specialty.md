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