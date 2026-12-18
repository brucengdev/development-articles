---
title: "xUnit MemberData only returns one test"
date: "2024-07-08"
original: "http://localhost/dev/?p=872"
categories: ["Uncategorized"]
tags: [".NET", "xUnit", "TDD"]
---

I found this issue when the test data is very large (some large JSON and GraphQL query strings). For some reason MemberData only generates one test, probably some limitation or an edge case that xUnit does not handle.

In this case, the way to solve this problem is to generate a very small test parameter, and then in the test run the generation code to create other test values. Then xUnit will work correctly.
