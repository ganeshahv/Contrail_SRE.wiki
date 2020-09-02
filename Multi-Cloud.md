### Azure

1. Azure only supports Availability Zones in certain regions.
1. Virtual Network Gateways are used for Hybrid Connectivity termination constructs for VPN or Express Route.
1. ResourceGroup groups items together for better organization control of a specific workload.
1. AD Tenant is the top level organizational structure in Azure.
1. Azure Virtual WAN as a platform does not provide encryption within the cloud, a multi-cloud architecture, nor supports 3rd party devices in the HUB.
1. ExpressRoute circuit in Azure can terminate on ExpressRoute Gateway or Virtual Network Gateway.
1. NVA in Azure is a 3rd party device in the Azure marketplace.
1. SNAT required for traffic symmetry and User Defined Route Management at scale are the challenges with using an NVA to provide spoke to spoke communication in Azure.

### GCP

1. GCP private dedicated connectivity is referred to as Cloud Interconnect.
1. A Virtual Machine is an example of a Zonal Resource.
1. A VPC is an example of a Global Resource.
1. For a single user, GCP resources are structurally organized in a Project.
1. Auto Mode in GCP means subnets are created in each region.
1. GCP supports dynamic routes within the cloud.

### OCI

1. Virtual cloud networks are called VCN in OCI.
1. OCI subnets are not tied to Availability Domains.
1. There can be 5 DRGs in an OCI Region.
1. Overlapping IPs are not allowed when peering VCNs in OCI.
1. In OCI you need to specify a Compartment ID when creating resources.