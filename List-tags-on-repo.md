### External repo

```
curl -u username:password -X GET "https://hub.juniper.net/v2/contrail/contrail-vrouter-agent/tags/list" | json_pp
```

### Internal repo

Catalog - `curl http://IP:Port/v2/_catalog | json_pp`

Tags - `curl http://IP:Port/v2/contrail-test-test/tags/list | json_pp`

### RHoSP - Undercloud node

Catalog - `curl 192.168.24.1:8787/v2/_catalog`
