---
title: "Disable button on submit using javascript to prevent double clicking"
date: "2015-11-06"
original: "http://localhost/dev/?p=62"
categories: ["Uncategorized"]
tags: ["Issues", "Debug", "javascript", "hacking"]
---

Disable button on submit instead of onclick  
  
Use this code?  
  

Button is not firing postBack because you have disabled this. The approach to avoid multiple postBack is to have two buttons side by side. Real and dummy. On first click hide/delete the real button and show the dummy one

```
<asp:Button ID="Button1" runat="server" Text="Button" OnClick="Button1_Click" ClientIDMode="Static" OnClientClick="disableButton();"/>

<asp:Button ID="ButtonDummy" runat="server" Text="Button" ClientIDMode="Static" OnClientClick='return false;' style="display:none;"/>
```

and JS:

```
function disableButton() {

 $("#Button1").hide();

 $("#ButtonDummy").show();

 return true;
 }
```

|  |
| --- |
| [share](http://stackoverflow.com/a/27837573 "short permalink to this answer")[improve this answer](http://stackoverflow.com/posts/27837573/edit) |
