Welcome to the consul-note wiki!


home page of consul ↓  
https://www.consul.io/

# What is consul?

from the official website :
> HashiCorp Consul is a service networking solution that enables teams to manage secure network connectivity between services and across on-prem and multi-cloud environments and runtimes. Consul offers service discovery, service mesh, traffic management, and automated updates to network infrastructure device. You can use these features individually or together in a single Consul deployment.

for my understanding , in short
- consul is a Service Registry , provided by HashiCorp 
- which can be used to manage 
  - service discovery, 
  - service mesh, 
  - traffic management, 
  - automated updates to network infrastructure device 
  - ...
- can be used in on-prem and multi-cloud environments and runtimes
- open source 
- written in Go
- based on Raft Consensus Algorithm
- also provide a UI(web) for management
- all packaged in a single binary file

# other similar tools

- etcd (by CoreOS , used by k8s)
- zookeeper (by Apache)
- eureka (by Netflix)
- Nacos (by Alibaba)
- ... 

compare   


↓ THIS TABLE NEED TO CHECK AGAIN (refer the Eureka lecture) ↓

|Attribute|Eureka|Nacos|Consul|Zookeeper|
|----|----|----|----|----|
|CAP|AP|AP+CP|CP|CP|
|health check|Client Beat| TCP/HTTP/MySQL/Client Beat|TCP/HTTP/GRPC|keep alive|
|avalanche protection|yes|yes|no|no|
|auto dis-register instance|yes|yes|no|yes|
|protocol|HTTP|HTTP/DNS|HTTP/DNS|TCP|
|service discovery|yes|yes|yes|yes|
|mutli datacenter|yes|yes|yes|no|
|sync across registry|no|yes|yes|no|
|SpringCloud Integration|yes|yes|yes|yes|

#  Agent

official doc ↓  
https://developer.hashicorp.com/consul/docs/agent

