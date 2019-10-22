### BGP

> set protocols bgp group <bgp_group> import set-udp-encap_import

> set protocols bgp group <bgp_group> export set-udp-encap

### Policy

> set policy-options policy-statement set-udp-encap term 1 from instance <VRF_name>

> set policy-options policy-statement set-udp-encap term 1 then community add udp

> set policy-options policy-statement set-udp-encap term 1 then accept

> set policy-options policy-statement set-udp-encap_import term 1 from community udp

> set policy-options policy-statement set-udp-encap_import term 1 then accept

> set policy-options community udp members 0x030c:64512:13
