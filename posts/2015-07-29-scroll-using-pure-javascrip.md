---
title: "scroll using pure javascript"
date: "2015-07-29"
original: "http://localhost/dev/?p=103"
categories: ["Uncategorized"]
---

To scroll down to an element in the page. The best way is to use function scrollIntoView  
  
Pure javascript  
  
var theElement = document.getElementById('yourElementId');  
theElement.scrollIntoView();  
  
  
Using jquery to select element:  
  
$(SELECTOR)[0].scrollIntoView();
