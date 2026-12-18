---
title: "IndexOutOfRange error with Dictionary in C#"
date: "2024-12-04"
original: "http://localhost/dev/?p=881"
categories: ["Uncategorized"]
---

This happens when you are adding data to the Dictionary<TKey, TValue> from multiple threads, the underlying implementation is using arrays.

To solve, switch to use ConcurrentDictionary, and use GetOrAdd.
