---
title: "Unity game shows purple screen on older Android device, \"your device doesn't meet minimum requirements...\""
date: "2019-06-25"
original: "http://localhost/dev/?p=605"
categories: ["Problems"]
tags: ["Unity"]
---

Go to Build Settings -> Player Settings -> Other settings -> Rendering.

Set Auto Graphics API to true. On some older devices there wouldn't be Vulkan API and the game wouldn't work.
