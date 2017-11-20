# hammerOID Development Milestone and Roadmap

## Current Version 0.8 

* Stable Templates and script server for Per-Host and Global statistics
* Automatically add templates for new hosts
* Settings page with adequate controls for automation
* Automation is capable of reasonable OID number hunting in about half a day of cycle and in about 80-90% of cases.
* Automation single learning cycle.
* Uninstall capable of restoring the original max_oids.

## Version 0.9 Target

* Automation relearn control
* hammerOID tab and auth realm
* table with latest information and actionable buttons
  * set host as excluded from auto-OID  
  * set host as "locked in" with auto-OID results, no rollback to original max_oids
* manual OID seek 
  * between polls
  * reporting

## Version 0.95 Target

* background plugin installation processes spawned for adding graphs to existing hosts.  The current sit-and-wait is driving me crazy.

## Version 0.96 Target 

* anonymised usage statistics, likely using AWS SQS or rabbitMQ for php delivery.  Considering signing, encryption options.







