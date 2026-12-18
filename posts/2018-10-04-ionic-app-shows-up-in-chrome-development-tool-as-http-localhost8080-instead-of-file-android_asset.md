---
title: "Ionic app shows up in Chrome development tool as http://localhost:8080 instead of file:///android_asset/..."
date: "2018-10-04"
original: "http://localhost/dev/?p=548"
categories: ["Problems"]
tags: ["Ionic", "Cordova"]
---

Somehow uninstall the cordova plugin  cordova-plugin-ionic-webview changes this.
The application will then fall back to the old webview and so when trying to do a cors call, it won't try to send a preflight request OPTIONS.
