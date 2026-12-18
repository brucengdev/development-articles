---
title: "Configure xdebug and XAMPP with netbeans"
date: "2015-07-29"
original: "http://localhost/dev/?p=104"
categories: ["Uncategorized"]
---

open php.ini and uncomment, modify, add these lines  
  
[XDebug]  
zend\_extension = "C:xamppphpextphp\_xdebug.dll"  
;xdebug.profiler\_append = 0  
;xdebug.profiler\_enable = 1  
;xdebug.profiler\_enable\_trigger = 0  
;xdebug.profiler\_output\_dir = "C:xampptmp"  
;xdebug.profiler\_output\_name = "cachegrind.out.%t-%s"  
xdebug.remote\_enable = 1  
xdebug.remote\_handler = "dbgp"  
xdebug.remote\_host = "127.0.0.1"  
xdebug.remote\_port=9000  
xdebug.remote\_mode=req  
xdebug.idekey="netbeans-xdebug"  
;xdebug.trace\_output\_dir = "C:xampptmp"  
  
  
make sure the line "zend\_extension..." is uncommented andxdebug.remote\_enable is set to 1.  
  
xdebug.idekey should be set to be the same as Netbeans' PHP debug setting, by default it's "netbeans-xdebug". Same for remote\_port and remote\_mode.
