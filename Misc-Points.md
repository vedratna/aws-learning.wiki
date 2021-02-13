* ELB and Auto scaling can be used to manage scalability across multi AZ in single region.
* For multi region scalability, Route53 routing policy should be used.
* Point in time recovery would be capable to recover RDS db till 5 mins before crash using automated backup and transaction logs.
* RTO - Recovery Time Objective - Acceptable Max Time to recover from disaster. If RTO is 2 hours that means system can afford at max downtime of 2 hours after disaster.
* RPO - Recovery Point Objective - Acceptable Max Duration of Data loss. If RPO is 1 hour, that means system can afford at max to loose data of 1 hour only in case of disaster, in short system should be able to recover with all the data 1 hour back from the disaster. If system crashed at 4 PM, it should be able to recover minimum with the data it has till 3 PM on the same date.
* A record is mapping of domain/subdomain to ip address
* CNAME is mapping of domain/subdomain to another domain/subdomain but it does not support zone apex or naked domain
* Alias record is specific to Route53, but it supports zone apex or named domain. It is also very useful to map web url to aws internal resources like ELB, S3 and others because it takes care of updating A records of internal resources whenever there is any change in ip address.
* AWS Backup is one place from where you can automate backups for all storage like EBS, RDS, S3, EFS and others by creating backup plan.
* Amazon DataSync is used to transfer on-premise data to amazon cloud. Generally it is 10x faster than other service.
* Snowball import is for offline and more than 10 TB of data transfer while DataSync is used for online data transfer.
* Storage Gateway is for transfer of data, continuous synchronisation and access of data. It act as a server and transfer data can be accessed hence can be used for regular and routine data operation that we do on premise. While DataSync act as a client and used only for transfer of data. Transferred data can't be accessed through DataSync. 