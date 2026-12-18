---
title: "Connect from host to VM in VirtualBox and allow Internet in VM"
date: "2018-04-23"
original: "http://localhost/dev/?p=506"
categories: ["Tips and tricks"]
tags: ["VirtualBox", "VM"]
---

In order to do this, setup 2 network adapters for the VM, first one use NAT so the VM has access to the Internet through the host.
The second adapter is set to Host-only.
in the VM, run ipconfig and use the IP address of the VM under the host-only network to access from the host.
Use the default gateway to access host from inside the VM
