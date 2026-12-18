---
title: "Beware of immutable types like DateTime and String"
date: "2014-12-09"
original: "http://localhost/dev/?p=141"
categories: ["Uncategorized"]
---

It turns out that DateTime.AddDays returns a new instance of DateTime instead of modifying the existing instance. This is because DateTime is immutable.
