---
title: "Load SP.js and execute your code after it's fully loaded"
date: "2015-11-02"
original: "http://localhost/dev/?p=69"
categories: ["Uncategorized"]
---

```
SP.SOD.executeFunc('sp.js', 'SP.ClientContext', function(){

 //your code goes here...

});
```
