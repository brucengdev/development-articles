---
title: "Bad Gateway and request header too long errors in nginx reverse proxy server"
date: "2020-06-04"
original: "http://localhost/dev/?p=735"
categories: ["Problems"]
tags: ["nginx"]
---

When the response header is too large, nginx will reject it and return 502 Bad Gateway, this is because the default proxy buffer size is not large enough.

If you inspect the error.log file under /var/nginx, you will find this error

upstream sent too big header while reading response header from upstream

Change the following settings under location to fix this issue by making the buffers larger

proxy\_buffer\_size 128k;  
proxy\_buffers 4 256k;  
proxy\_busy\_buffers\_size 256k;

After fixing this, if you encounter error: Request header or cookie too long. You can fix it by setting the buffer size for client header under server configuration context.

large\_client\_header\_buffers 4 24k
