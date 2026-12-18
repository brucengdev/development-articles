---
title: "This document already has a ' DocumentElement ' node"
date: "2016-10-11"
original: "http://localhost/dev/?p=399"
categories: ["Problems"]
tags: ["C#", "XML", "XmlDocument"]
---

I faced this exception while trying to generate a xml document programmatically in C# using XmlDocument and XmlElement.
I didn't know what was going on, and then I figured out that I was adding multiple elements to the XmlDocument. To solve this, add a "root" element to XmlDocument and then add multiple child elements within the root. The XmlDocument is supposed to only contain 1 child element as expected in XML.
