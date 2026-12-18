---
title: "Add code behind to SharePoint 2013 master page"
date: "2016-02-17"
original: "http://localhost/dev/?p=37"
categories: ["Uncategorized"]
tags: ["ASP.NET", "Sharepoint", "Issues"]
---

One way is to add delegate control to master page. Follow the article: <http://www.sharepointpals.com/post/Step-by-step-procedures-to-create-a-delegate-control-in-SharePoint-2010>  
  
However for some reason, it's required to set ControlSrc to "~/\_ControlTemplates/15/..." or else the control won't be used.
