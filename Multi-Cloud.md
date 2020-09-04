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

### MCNA
1. Cloud Core, Operations, and Access are the main pillars of the MCNA.
1. Security and Visibility is inserted throughout the MCNA Architecture.
1. Normalized Data Plane, Centralized Control Plan which are repeatable across cloud providers is a benefit of having a Multi-Cloud Network Architecture
1. Go Build, Vendor Lock In and Black Box are some of the Customer Challenges in cloud.
1. Transit is the most important aspect of any multi-cloud network.
1. The Cloud Core layer of the MCNA provides Normalized Data plane across clouds.
1. Cloud Access in MCNA provides common access for SDWAN, Direct Connect options from cloud providers and VPN connectivity.
1. The core principal of MCNA is a multi-cloud network and security framework for consistent deployment across clouds.

### Aviatrix
1. Aviatrix Transit Solution is built using Aviatrix IPSEC for encryption by default with option for high performance.
1. Cloud environments are not natively encrypted, are limited to 1.25G and tied to a single core within compute.
1. Controller, Gateways and Co-Pilot are the components within the Aviatrix Platform.
1. Native solutions build tunnels across a single core only limiting the IPSEC to 1.25G.
1. The Aviatrix FQDN Egress Filter supports both centralized and distributed egress methods.
1. Aviatrix can extend native AWS features like Guard Duty to provide enforcement of alerts.
1. Aviatrix Transit provides End to End Encryption, is repeatable across Clouds and ensures complete visibility and control.
1. With Aviatrix HPE, customers can get near line rate encryption within the cloud, between clouds and between on-prem and cloud.
1. Aviatrix can provide filtering of partner route advertisements through a BGP Approval Process.