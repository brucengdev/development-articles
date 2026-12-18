---
title: "Read SharePoint workflow status in JavaScript"
date: "2015-12-08"
original: "http://localhost/dev/?p=49"
categories: ["Uncategorized"]
tags: ["Sharepoint", "Issues", "javascript"]
---

Source: <http://sharepoint.stackexchange.com/questions/94648/sharepoint-2013-check-workflow-status-programmatically-javascript>  
  
var context = new SP.ClientContext.get\_current();  
  var web = context.get\_web();  
  var list = web.get\_lists().getByTitle(listTitle);  
  var listItem = list.getItemById(listItemId);    
  context.load(listItem);  
  context.executeQueryAsync(  
     function() {  
       var workflowStatusField = listItem.get\_parentList().get\_fields().getByTitle(workflowTitle); //get workflow status field  
       var workflowStatusValue = listItem.get\_item(workflowTitle); //get workflow status field value  
       success(workflowStatusValue);  
     },  
     error  
  );
