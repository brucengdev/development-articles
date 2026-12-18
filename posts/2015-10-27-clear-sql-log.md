---
title: "Clear SQL Log"
date: "2015-10-27"
original: "http://localhost/dev/?p=74"
categories: ["Uncategorized"]
tags: ["SQL"]
---

Use the following query  
  
USE [DBName]  
GO  
ALTER DATABASE [DBName] SET RECOVERY SIMPLE WITH NO\_WAIT  
DBCC SHRINKFILE(DBName\_log, 1)  
ALTER DATABASE [DBName] SET RECOVERY FULL WITH NO\_WAIT  
GO
