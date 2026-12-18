---
title: "Debug JS by breaking when a variable changes"
date: "2017-03-16"
original: "http://localhost/dev/?p=461"
categories: ["Problems"]
tags: ["debugging", "Javascript. Firefox"]
---

This can be accomplished in Firefox by using Object.prototype.watch('prop', function(){debugger;});
Very useful at times.
