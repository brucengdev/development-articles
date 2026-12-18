---
title: "Read single aggregate historical values from OPC UA"
date: "2020-04-29"
original: "http://localhost/dev/?p=715"
categories: ["Problems", "Tips and tricks"]
tags: ["OPC UA"]
---

When reading processed historical data from OPC UA server, if you don't set processing interval, only one value will be returned.

So if you use aggregation function Max from StartTime to EndTime, if you don't specify the processing interval, it will return the maximum value from start time to end time.

If you specify the processing interval to 1 hour, it will return multiple max values for each hour within StartTime to EndTime.
