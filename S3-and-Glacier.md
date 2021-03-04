* Maximum Size: 5TB
* Largest Object in a single PUT: 5GB
* Recommended to use multipart upload if object is larger than 100MB
* S3 storage classes/tiers: standard, intelligent tiering, standard IA, standard one oz IA, s3 Glacier, s3 Glacier Deep Archive
* The S3 Intelligent-Tiering storage class is designed to optimize costs by automatically moving data to the most cost-effective access tier, without performance impact or operational overhead. It works by storing objects in two access tiers: one tier that is optimized for frequent access and another lower-cost tier that is optimized for infrequent access. For a small monthly monitoring and automation fee per object, Amazon S3 monitors access patterns of the objects in S3 Intelligent-Tiering, and moves the ones that have not been accessed for 30 consecutive days to the infrequent access tier. If an object in the infrequent access tier is accessed, it is automatically moved back to the frequent access tier. There are no retrieval fees when using the S3 Intelligent-Tiering storage class, and no additional tiering fees when objects are moved between access tiers. It is the ideal storage class for long-lived data with access patterns that are unknown or unpredictable.
* S3 standard: replicated >= 3 AZ, 
* S3 Intelligent Tiering: replicated >= 3 AZ, Minimum storage 30 days, Monitoring and Automation fees. No other fees
* S3 standard IA: replicated >=3 AZ, Minimum storage 30 days, Minimum Billable size 128 KB, Retrieval fees is higher than standard
* S3 standard one AZ IA: Minimum storage 30 days, Minimum Billable size 128 KB, Retrieval fees is higher than standard
* S3 Glacier : replicated >=3 AZ, Minimum storage 90 days, Minimum Billable size 40 KB. Retrieval fees is higher than s3 IA and take few mins to hours.
* S3 Glacier deep Archive: replicated >=3 AZ, Minimum storage 180 days, Minimum Billable size 40 KB. Retrieval fees is higher than Glacier and take few hours.
* AWS Elemental MediaStore is an AWS storage service optimized for media. It gives you the performance, consistency, and low latency required to deliver live streaming video content. AWS Elemental MediaStore acts as the origin store in your video workflow. Its high performance capabilities meet the needs of the most demanding media delivery workloads, combined with long-term, cost-effective storage. (underneath it uses s3)

### Glacier
* There can be 1000 Vaults per region in Account
* Archives in Vault are immutable
* A Vault can have unlimited no. of Archives
* An Archive can size upto 4TB
* Retrieval from Glacier can be through Expedite, Standard or Bulk.
* You can Retrieve specific data from Archive  