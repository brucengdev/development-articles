---
title: "Moq Returns method missing"
date: "2016-05-26"
original: "http://localhost/dev/?p=268"
categories: ["Problems"]
tags: ["C#", "Testing", "QA", "Unit Testing"]
---

If the return type is of a class that is not referenced by the test project, Returns() won't show up, adding a reference to the assembly/project containing the return type will fix this.
