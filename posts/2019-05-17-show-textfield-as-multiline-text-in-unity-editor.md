---
title: "Show textfield as multiline text in Unity Editor"
date: "2019-05-17"
original: "http://localhost/dev/?p=579"
categories: ["Problems", "Tips and tricks"]
---

Simply add the following directive right above the public property

[TextArea(numberOfLines, numberOfColumns)]

public string MyProperty;
