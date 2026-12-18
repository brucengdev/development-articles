---
title: "Cannot find Certificate when configuring IIS bindings"
date: "2019-06-19"
original: "http://localhost/dev/?p=598"
categories: ["Problems"]
tags: ["IIS", "Security", "Certificates"]
---

When configuring bindings, IIS list certificates in the personal store.

So when generating a certificate using Powershell or Openssl, make sure the cert is in the Personal store. Then it will show up when configuring SSL bindings in IIS manager.

In order for the browsers to trust the cert, install self-signed certs to the trusted root CA store. But don't remove it from Personal store, because it's needed for bindings.
