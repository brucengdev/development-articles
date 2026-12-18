---
title: "Node is not found in Ubuntu"
date: "2018-04-18"
original: "http://localhost/dev/?p=490"
categories: ["Problems", "Tips and tricks"]
tags: ["Linux", "Ubuntu", "NodeJs"]
---

When running nodejs application on ubuntu
this is because the package manager named the application nodejs instead of node
make a symlink from nodejs to node and it should work
sudo ln -s /usr/bin/nodejs /usr/bin/node
