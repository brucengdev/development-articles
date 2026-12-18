---
title: "Finding the code that started an Ajax request from Chrome Dev Tools"
date: "2017-03-07"
original: "http://localhost/dev/?p=454"
categories: ["Uncategorized"]
tags: ["Debug"]
---

It's possible to trace back to the code that triggered an Ajax call from the Network tab of the Chrome Developer Tools.
From the network tab, simply check the initiator column of the request list, by hovering the mouse over it the stack trace that lead to that request will be displayed.
