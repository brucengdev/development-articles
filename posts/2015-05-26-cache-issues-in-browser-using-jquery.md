---
title: "Cache issues in browser using jQuery"
date: "2015-05-26"
original: "http://localhost/dev/?p=120"
categories: ["Uncategorized"]
---

To prevent caching of AJAX calls, either  
  
use POST requests, POST requests are never cached.  
  
use GET requests with caching disabled.  
  
$.ajax({  
type: "GET",  
cache: false,  
url:"example.html"  
}).done(function(returnedData){  
//do something  
});
