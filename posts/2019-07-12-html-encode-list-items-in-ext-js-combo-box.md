---
title: "Html encode list items in Ext JS combo box"
date: "2019-07-12"
original: "http://localhost/dev/?p=622"
categories: ["Problems"]
tags: ["Ext JS"]
---

Use this in the config for the combo box. Replace display with the actual name of the display field.

```
listConfig: {
    itemTpl: '<tpl for=".">{display:htmlEncode}</tpl>'
},
```
