---
title: "Could not find support-vector-drawable.aar (com.android.support:support-vector-drawable:27.1.1)"
date: "2018-10-24"
original: "http://localhost/dev/?p=557"
categories: ["Problems"]
tags: ["Ionic", "Cordova", "build"]
---

In build.gradle under platforms/android
Under allprojects => repositories, add google() before jcenter()
