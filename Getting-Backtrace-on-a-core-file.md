### Get the contrail-debug docker and copy the debug binary

> docker run --entrypoint /bin/bash  --network=host -it 10.204.217.152:5000/contrail-debug:1909-28

> docker cp vigilant_blackwell:/usr/lib/debug/usr/bin/contrail-vrouter-agent.debug ./

> gdb contrail-vrouter-agent.debug core.contrail-vroute.168.fta-ospcompute-0.1572581012

