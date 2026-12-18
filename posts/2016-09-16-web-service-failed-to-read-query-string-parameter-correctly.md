---
title: "Web service failed to read query string parameter correctly"
date: "2016-09-16"
original: "http://localhost/dev/?p=368"
categories: ["Problems"]
tags: ["Web API", "REST", "web service"]
---

For certain characters when putting in query string parameters they need to be URL encoded or they will cause problem to the web service.
I faced this problem with the # character, encoding it and use %23 instead solved the problem.
