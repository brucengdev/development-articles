---
title: "Copy all regex matched items using powershell"
date: "2015-01-11"
original: "http://localhost/dev/?p=129"
categories: ["Uncategorized"]
---

$text = cat file.txt  
$regex = [regex] 'your regex'  
$match = $regex.Match($text)  
$result = ""  
while($match.Success)  
{  
$result = $result + $match.Value + "`r`n"  
$match = $match.NextMatch()  
}  
$result | Out-File result.txt
