* ELB and Auto scaling can be used to manage scalability across multi AZ in single region.
* For multi region scalability, Route53 routing policy should be used.
* Point in time recovery would be capable to recover RDS db till 5 mins before crash using automated backup and transaction logs.
* RTO - Recovery Time Objective - Acceptable Max Time to recover from disaster. If RTO is 2 hours that means system can afford at max downtime of 2 hours after disaster.
* RPO - Recovery Point Objective - Acceptable Max Duration of Data loss. If RPO is 1 hour, that means system can afford at max to loose data of 1 hour only in case of disaster, in short system should be able to recover with all the data 1 hour back from the disaster. If system crashed at 4 PM, it should be able to recover minimum with the data it has till 3 PM on the same date.
* A record is mapping of domain/subdomain to ip address
* CNAME is mapping of domain/subdomain to another domain/subdomain but it does not support zone apex or naked domain
* Alias record is specific to Route53, but it supports zone apex or named domain. It is also very useful to map web url to aws internal resources like ELB, S3 and others because it takes care of updating A records of internal resources whenever there is any change in ip address.