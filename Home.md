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

> ↑ THIS TABLE NEED TO CONFIRM ↑  
(i just copy this from the video , not sure if it's correct)

> About CAP: https://en.wikipedia.org/wiki/CAP_theorem  
> ![cap](https://upload.wikimedia.org/wikipedia/commons/thumb/c/c6/CAP_Theorem_Venn_Diagram.png/220px-CAP_Theorem_Venn_Diagram.png)

# Consul Architecture

## Overview

from the official website :

![Consul Architecture](https://developer.hashicorp.com/_next/image?url=https%3A%2F%2Fcontent.hashicorp.com%2Fapi%2Fassets%3Fproduct%3Dconsul%26version%3Drefs%252Fheads%252Frelease%252F1.16.x%26asset%3Dwebsite%252Fpublic%252Fimg%252Fconsul-arch%252Fconsul-arch-overview-control-plane.svg%26width%3D960%26height%3D540&w=1080&q=75)

Components or Concepts of the Consul Architecture
- Data center :  
  - the actual physical infra 
- cluster
- Agent
- LAN gossip pool


##  Agent 

official doc ↓  
https://developer.hashicorp.com/consul/docs/agent

so in short , Agent is a ```Consul``` daemons that implement Consul control plane functionality.

Agent can be run in 3 modes
- server mode
- client mode
- dev mode ※

### dev mode

※ dev mode is kind of special , let's talk about it first

Dev is more like a demo mode , mainly used for development and testing , or learning purpose  
Highly not recommended for production use

Basically , it's a single node cluster , have all the features of a server node , with some additional features





