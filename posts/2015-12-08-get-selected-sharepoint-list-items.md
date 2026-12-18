---
title: "Get selected SharePoint list items using Javascript"
date: "2015-12-08"
original: "http://localhost/dev/?p=50"
categories: ["Uncategorized"]
tags: ["ASP.NET", "Sharepoint", "javascript"]
---

var ctx = SP.ClientContext.get\_current();  
  
   var items = SP.ListOperation.Selection.getSelectedItems(ctx);
