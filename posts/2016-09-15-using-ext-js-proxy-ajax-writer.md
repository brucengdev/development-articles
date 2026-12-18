---
title: "Using Ext JS proxy ajax writer"
date: "2016-09-15"
original: "http://localhost/dev/?p=360"
categories: ["Tips and tricks"]
tags: ["Ext JS", "Web API", "REST"]
---

The default behaviour of Ext JS proxy ajax writer seems to be to always use POST. Whenever trying to create/update/delete a record, a JSON object will be sent to the server in the request payload through POST.
It might be possible to configure the proxy and writer to use other HTTP methods like PUT and DELETE, but I haven't seen any documentation on this yet.
The Id field is always included. So there are 3 cases

- When the request is to create/update the record, the fields with data will be included. Example: {"Id":1, "Name":"Tom"}. Using the Id the server can determine whether it's a update or create request if a record with same Id already exists.
- When deleting a record, only the Id is included in the JSON object. Example: {"Id": 1}. The server can determine that it's a delete request by checking the number of properties the JSON object has.

If the server is written in ASP.NET Web API, it's important to read the request body and process it manually instead of using a parameter in the method and let the framework do the deserialization automatically, because then it will not be possible to count the number of properties the object original has, the deserialized object has all properties with default values for missing ones.
