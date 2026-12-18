---
title: "ExtJS grid column resize final event"
date: "2018-04-18"
original: "http://localhost/dev/?p=482"
categories: ["Tips and tricks"]
tags: ["Ext JS"]
---

When user resizes a column in a grid, the columnresize event is triggered multiple times for all changed columns
To do something only after all those columns are changed, handle afterlayout event instead
