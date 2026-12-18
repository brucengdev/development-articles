---
title: "New-SelfSignedCertificateEx , adding basic constraints to certificate for Android"
date: "2019-06-19"
original: "http://localhost/dev/?p=596"
categories: ["Problems"]
tags: ["Security", "Certificates", "SSL"]
---

Add the following parameter to the command. **Remember to replace the double quotes.**

TextExtension=("2.5.29.19={text}CA:True")
