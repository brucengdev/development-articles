---
title: "ASP.NET Core Middleware not executed"
date: "2020-03-19"
original: "http://localhost/dev/?p=698"
categories: ["Problems"]
tags: ["ASP.NET Core"]
---

When developing ASP.NET Core applications, if for some reason the breakpoints never hit when the browser tries to refresh or makes requests to the server.

One possible reason is that the responses are cached by the client, this is especially the case with static files. Use Ctrl-F5 in the browser to clear the cache. If the browser uses the data in the cache instead, there won't be any requests to the server.

This of course applies to any other backend technologies, no requests, no breakpoint hits.
