Path on the compute node: /var/lib/contrail/loadbalancer/haproxy/efba6ecf-4da2-4a8c-a116-1048f09555a6/haproxy.conf

```
global
        daemon
        user haproxy
        group haproxy
        log /var/run/contrail/loadbalancer/haproxy.log.sock local0
        log /var/run/contrail/loadbalancer/haproxy.log.sock local1 notice
        tune.ssl.default-dh-param 2048
        ssl-default-bind-ciphers ECDH+AESGCM:DH+AESGCM:ECDH+AES256:DH+AES256:ECDH+AES128:DH+AES:ECDH+3DES:DH+3DES:RSA+AESGCM:RSA+AES:RSA+3DES:!aNULL:!MD5:!DSS
        ulimit-n 200000
        maxconn 65000
        stats socket /var/lib/contrail/loadbalancer/haproxy/efba6ecf-4da2-4a8c-a116-1048f09555a6/haproxy.sock mode 0666 level user
defaults
        log global
        retries 3
        option redispatch
        timeout connect 5000
        timeout client 300000
        timeout server 300000
frontend a7075fac-fae7-4142-a6de-3a7ce75ae4e9
        option tcplog
        bind 10.10.10.10:999
        mode tcp
        default_backend 5e647a0d-0221-4c87-a7bd-8a74512bf8e4
backend 5e647a0d-0221-4c87-a7bd-8a74512bf8e4
        mode tcp
        balance roundrobin
        timeout check 5s
        server 55d5e041-3d0d-4b12-a382-4d3a580becd8 10.10.10.5:80 weight 1 check inter 5s fall 3
        server 351c4cbe-45ec-4af6-8837-9cd0a226c970 10.10.10.4:80 weight 1 check inter 5s fall 3
```