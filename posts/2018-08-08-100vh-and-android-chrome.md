---
title: "100vh and Android Chrome"
date: "2018-08-08"
original: "http://localhost/dev/?p=525"
categories: ["Uncategorized"]
tags: ["Web", "Android", "Chrome"]
---

While working to my our product work with mobile devices, I encountered this issue with Chrome for Android.
It seems that setting an element height to 100vh will include the height of the Chrome Address bar and tabs. This is designed so that when user scrolls down the address bar and tabs will go away to show the web page using the whole screen(except the notification shade, of course).
Where as in Chrome for desktop, 100vh only includes the height of the viewing area below the address bar.
Because of this feature, website that looks correctly in desktop may not work correctly in mobile, need to keep this in mind. Use Android Chrome remote debugging feature to debug the website in Chrome for Android.
