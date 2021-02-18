# Scenario
A HMaster pod has restarted. If the HMaster pod that restarted is the active HMaster, then the backup HMaster pod will become the active HMaster. If the HMaster pod that restarted is the backup HMaster, then there is essentially no effect on normal operations. In both cases another HMaster pod will be created. 
## Steps
There is no action required.

If you want to determine why the HMaster pod restarted follow these steps:


* Log into Kibana or Cloud Manager
  * Kibana
    * Filter for the HMaster pod that was restarted.
    * Filter for “error” or “exception”
  * Cloud Manager
    * Select your time range
    * Select prebuilt search (Exception or Hbase)