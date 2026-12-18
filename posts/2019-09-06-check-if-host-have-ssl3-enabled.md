---
title: "Check if host have ssl3 enabled"
date: "2019-09-06"
original: "http://localhost/dev/?p=635"
categories: ["Problems", "Tips and tricks"]
tags: ["Linux", "Security", "tls"]
---

Use nmap in linux or cygwin/mingw

nmap --script ssl-enum-ciphers [hostname]

Source: <https://unix.stackexchange.com/questions/163184/how-to-check-server-for-sslv3-connection-if-there-isnt-any-openssl-package-on-i>
