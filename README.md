# OCI Fault Tolerance

> **Independent project.** This project is published by **TestThingsTech**. It is not an Oracle product and is not affiliated with, endorsed by, or supported by Oracle. It is provided as-is without warranty.

Run one or more Linux guest VMs on Oracle Cloud Infrastructure (OCI) and protect them against the failure of either of the two OCI worker instances. QEMU COLO replicates guest execution state and disk writes to the standby worker. If the active worker fails, a dedicated controller verifies that the failed worker is stopped before promoting the surviving guest copies. Each guest keeps its private IP through failover.

For example, run a web server in a protected guest and use the controller's fault-tolerance test to stop the active worker. The test measures when the website responds again and checks whether the guest rebooted or its application memory reset. Clients can see a brief interruption and may need to reconnect. The guests run on one worker until standby protection is rebuilt.

## Deploy on OCI

Get the deployment ZIP from [Releases](https://github.com/TestThingsTech/oci-fault-tolerance/releases). Upload the ZIP as a stack in OCI Resource Manager, enter your own tenancy and compartment details and administrator SSH public key, and review the Terraform plan before applying. Start with `README.txt` inside the ZIP for deployment and operating instructions.
