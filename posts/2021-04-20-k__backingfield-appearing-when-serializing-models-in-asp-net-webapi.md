---
title: "k__BackingField appearing when serializing models in ASP.NET WebAPI"
date: "2021-04-20"
original: "http://localhost/dev/?p=787"
categories: ["Problems"]
tags: ["ASP.NET", "ASP.NET WebAPI"]
---

WebAPI will add these if there is attribute [Serializable] added to the model.

Removing the attribute will solve this problem.
