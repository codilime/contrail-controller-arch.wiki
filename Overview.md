# Compute Node

Compute Node is a Contrail component. It's a hypervisor that is able to spawn VMs or containers. Every compute node must have an instance of vRouter Agent running.

Windows Server 2016 and Nano Server are new versions of Microsoft's OS, that can act both as Hyper-V hypervisor as well as Windows Containers host.

Nano Server running as Compute Node is currently not supported, due to lacking the capability of installing Hyper-V networking extensions.

# vRouter Agent

Note: The team sometimes refers to vRouter Agent simply as "vRouter", "Agent" or "vRA".

vRouter Agent is a Contrail agent that runs in userspace on a compute node. It has many functions. Most importantly:

* it communicates with Contrail Controller via XMPP protocol. Controller will inject rules and flows into the agent so that it enacts it's routing policies and implements network virtualization,
exposes an API for the hypervisor, that is used for registering newly created virtual machines or containers. This * is most notably used in Contrail-OpenStack integration, where Nova-Agent informs vRouter Agent whenever a new VM is spawned. On Windows, the API is exposed over a named pipe.
* communicates with the Forwarding Extension (three communication channels in total). Since vRouter Agent is a control plane component, it must inject all low level information like next hops, virtual interface information, routes and flows into the datapath component (the Forwarding Extension). See Agent-Extensioncommunication
* sometimes forwards packets from Forwarding Extension to Contrail Controller
* sometimes injects packets sent from Contrail Controller into the Forwarding Extension
