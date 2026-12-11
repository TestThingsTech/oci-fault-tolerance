# OCI Fault Tolerance

Deploy a two-worker QEMU COLO cluster and a dedicated controller on Oracle Cloud Infrastructure. The stack includes guest storage replication, private ingress failover, and a controller menu for managing Linux guests and measuring application recovery. Clients can experience a brief interruption during failover.

Get the deployment ZIP from [Releases](https://github.com/TestThingsTech/oci-fault-tolerance/releases). Upload the ZIP as a stack in OCI Resource Manager, enter your own tenancy and compartment details and administrator SSH public key, and review the Terraform plan before applying. Start with `README.txt` inside the ZIP for deployment and operating instructions.
