---
title: "Cannot retrieve properties in model after POST (MVC)"
date: "2019-07-29"
original: "http://localhost/dev/?p=626"
categories: ["Problems"]
tags: ["ASP.NET", "MVC"]
---

Model properties are all null after retrieving from POST request.

Check if they are properties instead of attributes.

Example: instead of

public String property;

Use

public String property { get; set; }
