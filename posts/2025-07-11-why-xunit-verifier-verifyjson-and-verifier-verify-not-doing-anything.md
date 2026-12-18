---
title: "Why xUnit Verifier.VerifyJson and Verifier.Verify not doing anything"
date: "2025-07-11"
original: "http://localhost/dev/?p=887"
categories: ["Problems"]
tags: ["ASP.NET", "Issues", "Unit Testing", "xUnit"]
---

If this happens, use the checklist

- For some versions of Verify.xUnit, you need to add [UsesVerify] attribute to your test class.
- Verifier.Verify methods are **asynchronous**, make sure the calls are **awaited**.
