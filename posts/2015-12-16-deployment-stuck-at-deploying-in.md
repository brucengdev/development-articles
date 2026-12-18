---
title: "Deployment stuck at deploying in Sharepoint Solutions Manager"
date: "2015-12-16"
original: "http://localhost/dev/?p=48"
categories: ["Uncategorized"]
tags: ["Sharepoint", "Issues"]
---

From Central Admin, go to  System Settings > Manage Farm Solutions, then "stop" the deployment of the WSP from there.  
Before deploying the solution using central admin, make sure that the sptimer service and sp web services root application pool is running on all servers (WFE and APP)  
The reason why it got stuck is that it couldn't complete the deployment on one or more servers. Make sure that all the servers are accessible and have enough space.
