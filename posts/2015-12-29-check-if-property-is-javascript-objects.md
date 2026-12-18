---
title: "Check if a property is a javascript object's own property"
date: "2015-12-29"
original: "http://localhost/dev/?p=45"
categories: ["Uncategorized"]
tags: ["javascript"]
---

```
for (var property in object) {
    if (object.hasOwnProperty(property)) {
        // do stuff
    }
}
```

```
Source: http://stackoverflow.com/questions/8312459/iterate-through-object-properties
```
