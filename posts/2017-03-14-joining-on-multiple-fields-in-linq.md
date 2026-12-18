---
title: "Joining on multiple fields in LINQ"
date: "2017-03-14"
original: "http://localhost/dev/?p=457"
categories: ["Problems"]
tags: ["C#", "LINQ"]
---

It's possible to join on multiple fields in LINQ using anonymous type
from item1 in data
join item2 in data
on new {item1.field1, item1.field2} equals new {item2.field1, item2.field2}
select new {
Field1 = item1.field1,
Field2 = item2.field2
}
