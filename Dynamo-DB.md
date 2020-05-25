* Minimum read capacity unit: 4KB
* Minimum write capacity unit: 1KB
* Maximum Item size: 400KB
* 10 GB per partition. If table size or Read capacity or Writ capacity (for example 10000 Unit) exceeds 10 GB, it creates another partition.
* Table can be scanned or query. Scanned is inefficient
* Query can be done on Partition Key alone or combination of Partition Key and Sort key.
* Query can be done on Local Index and Global index as well
* Local Index can be defined using same Partition Key and different Sort key. It can be defined only at the time of table creation.
* Global Index can be defined using different Partition Key and different Sort key. It can be defined at any time.
* Filter functionality on dynamo db doesn't reduce the read capacity.