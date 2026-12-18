---
title: "When migrating data between Sharepoint farms, use impersonation"
date: "2015-11-26"
original: "http://localhost/dev/?p=53"
categories: ["Uncategorized"]
tags: ["ASP.NET", "Sharepoint"]
---

ASP.NET impersonation allows the ASP.NET code to run as different users.

If you use only one account to migrate data between SharePoint farms, all the records will eventually be marked as modified by that account.

By using impersonation, you will be able to retain user history.
