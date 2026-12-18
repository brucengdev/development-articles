---
title: "How to \"Mock\" HttpClient in C# for unit testing"
date: "2020-09-30"
original: "http://localhost/dev/?p=756"
categories: ["Tips and tricks"]
tags: ["C#", "Unit Testing", ".NET"]
---

Follow this article

https://gingter.org/2018/07/26/how-to-mock-httpclient-in-your-net-c-unit-tests/

You cannot mock HttpClient, but you can mock the HttpMessageHandler that the HttpClient uses.

To use in unit tests, make sure HttpClient can be injected into the test class, then in tests create an instance of HttpClient with a mocked HttpMessageHandler.
