---
title: "Ways to debug ASP.NET and Sharepoint webparts"
date: "2015-11-02"
original: "http://localhost/dev/?p=70"
categories: ["Uncategorized"]
tags: ["ASP.NET", "Sharepoint", "Debug"]
---

Either run Debug from Visual Studio, which will retract and redeploy the project before deploying and more time consuming  
  
Or, From "Debug", select "Attach to process..." and attach the debugger to the w3wp.exe processes and start debugging. Make sure to open the browser and browse the site first to start the processes before attaching.
