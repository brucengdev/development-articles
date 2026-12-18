---
title: "Change DNS server in Ubuntu 18.04"
date: "2020-05-12"
original: "http://localhost/dev/?p=721"
categories: ["Problems"]
tags: ["Linux", "Ubuntu"]
---

In Ubuntu desktop 18.04, it seems that in order to change the DNS server, you need to open Network Manager in the UI and set the DNS server IP Address.

However it doesn't work until you restart or run sudo netplan apply.

If you use Ubuntu server, you need to modify a yaml file within yaml file, then run netplan apply.

Not sure why doing so in Ubuntu desktop doesn't work, though.
