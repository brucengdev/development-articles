---
title: "How to use EventLog in ASP.NET"
date: "2015-01-11"
original: "http://localhost/dev/?p=130"
categories: ["Uncategorized"]
---

First choose a log source name  
  
Then write a console app that writes an entry using that source name, run the app as an administrator.  
  
After that, you can use EventLog.WriteEntry(SOURCE\_NAME, errorMessage,..) to write log messages.
