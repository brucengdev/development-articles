---
title: "Invalid configuration in web.config file for <handlers>"
date: "2020-04-26"
original: "http://localhost/dev/?p=713"
categories: ["Problems"]
tags: ["ASP.NET", "IIS", "web.config"]
---

Search for "Turn Windows features on or off" and enable features under IIS -> WWW Services -> Application Development Features.

Enable ASP.NET 3.5 or 4.8, one of the features will enable handlers.

Maybe <handlers> is for ASP.NET Http Handlers.
