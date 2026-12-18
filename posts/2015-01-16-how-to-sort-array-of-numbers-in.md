---
title: "How to sort array of numbers in javascript"
date: "2015-01-16"
original: "http://localhost/dev/?p=125"
categories: ["Uncategorized"]
---

By default, Javascript sorts an array in a lexicographical way.  
  
To sort numeric array, provide a comparison function. Use the code below:  
  
myArray.sort(function(a,b) { return a - b; } );
