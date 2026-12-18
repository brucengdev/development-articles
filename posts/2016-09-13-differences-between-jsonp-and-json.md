---
title: "Differences between JSONP and JSON"
date: "2016-09-13"
original: "http://localhost/dev/?p=347"
categories: ["Tips and tricks"]
tags: ["javascript", "JSONP", "AJAX"]
---

Today I learned how Jsonp work, it basically makes use of HTML's script tag to retrieve the JSON data from a different domain/origin.
The returned data is in the form of func({...}) where func is any function that can be defined before hand in the client. A script element will be added to the DOM that loads the data and execute it like any normal JavaScript file. Since there is no restriction imposed in the script element, it can load from any server in different domains/ports, unlike Ajax.
Basically it's a hack. More details in the Stackoverflow answer: http://stackoverflow.com/a/2887218/5539403
