---
title: "Ext JS View controller control property"
date: "2019-12-14"
original: "http://localhost/dev/?p=664"
categories: ["Tips and tricks"]
tags: ["Ext JS"]
---

View controllers in Ext JS can only listen to events coming from controls within the parent view.

It cannot listens to events from other sources outside of the parent view, or global events.

Use Controllers to facilitate collaboration between view controllers and different views.
