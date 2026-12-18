---
title: "Mock Controller.User when unit testing"
date: "2020-06-13"
original: "http://localhost/dev/?p=746"
categories: ["Tips and tricks"]
tags: ["Unit Testing", "ASP.NET Core"]
---

<https://stackoverflow.com/questions/758066/how-to-mock-controller-user-using-moq>

Simply mock the ControllerContext and assign it to the controller before running the method that needs testing.
