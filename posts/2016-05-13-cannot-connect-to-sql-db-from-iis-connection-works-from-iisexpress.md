---
title: "Cannot connect to SQL DB from IIS, connection works from IISExpress"
date: "2016-05-13"
original: "http://localhost/dev/?p=18"
categories: ["Problems"]
tags: ["ASP.NET", "IIS", "SQL Server"]
---

Stackoverflow question/answer: <http://stackoverflow.com/questions/20723623/application-cannot-open-sql-connection-when-on-iis>
You can either give permission to the app pool from within SQL Server.
Or create a SQL Server user/pass, update the connection string to use User/Pass instead of Integrated Security
