---
title: "Get index of an item using linq"
date: "2014-12-03"
original: "http://localhost/dev/?p=144"
categories: ["Uncategorized"]
---

```
customers.Select((c,i) => new { Customer = c, Index = i })
         .Where(x => x.Customer.ID == 150)
         .Select(x => x.Index);
```
