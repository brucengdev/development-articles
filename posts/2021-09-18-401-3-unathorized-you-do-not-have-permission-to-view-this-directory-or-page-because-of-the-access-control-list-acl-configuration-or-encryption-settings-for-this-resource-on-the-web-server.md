---
title: "401.3 - unathorized - You do not have permission to view this directory or page because of the access control list (ACL) configuration or encryption settings for this resource on the Web server."
date: "2021-09-18"
original: "http://localhost/dev/?p=819"
categories: ["Problems"]
tags: ["IIS"]
---

Go to root node of IIS -> Authentication -> Anonymous Authentication, check which user the anonymous inherits the permissions from, set it to ApplicationPoolIdentity.

Then make sure the ApplicationPoolIdentity has permission to access the folder.
