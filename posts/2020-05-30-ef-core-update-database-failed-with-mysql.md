---
title: "EF Core Update-Database failed with MySQL"
date: "2020-05-30"
original: "http://localhost/dev/?p=726"
categories: ["Problems"]
tags: ["ASP.NET Core", "Entity Framework Core", "MySQL"]
---

When trying to use the code first approach of Entity Framework Core to generate database and tables using MySQL. When running Update-Database in the package console manager, it shows an error saying table \_\_efmigrationhistory doesn't exists.

After digging in Stackoverflow, it seems that it's a bug with the official MySQL connector. And at the time of this writing with this version 8.0.20 and .NET Core 3.1, this bug hasn't been fixed. The connector is supposed to create this table for migration.

<https://stackoverflow.com/a/46090571/9191495>

In order to solve this problem there are two solutions

-Don't use the official connector, use Pomelo.EntityFramework.MySql

<https://www.nuget.org/packages/Pomelo.EntityFrameworkCore.MySql>

-Alternatively create, the table yourself

```
CREATE TABLE `__EFMigrationsHistory` 
( 
    `MigrationId` nvarchar(150) NOT NULL, 
    `ProductVersion` nvarchar(32) NOT NULL, 
     PRIMARY KEY (`MigrationId`) 
);
```

It's a waste of time, but what can one do.
