---
title: "A feature with ID has already been installed in this farm"
date: "2014-12-10"
original: "http://localhost/dev/?p=139"
categories: ["Uncategorized"]
---

# SharePoint 2013: A feature with ID has already been installed in this farm

Saturday, January 11, 2014

[Sharepoint](http://weblogs.asp.net/sreejukg/Tags/Sharepoint) [SharePoint 2013](http://weblogs.asp.net/sreejukg/Tags/SharePoint%202013) [Visual Studio](http://weblogs.asp.net/sreejukg/Tags/Visual%20Studio) [Visual Studio 2013](http://weblogs.asp.net/sreejukg/Tags/Visual%20Studio%202013)

When you try to deploy a Visual Web Part you may get the following error.

> “Error occurred in deployment step 'Add Solution': A feature with ID 15/3e472a61-bbc9-4242-87c7-a07e8e3fab99 has already been installed in this farm. Use the force attribute to explicitly re-install the feature.”

See a sample screenshot of the error

> [![clip_image001](http://weblogs.asp.net/blogs/sreejukg/clip_image001_thumb_7CDAEACC.png "clip_image001")](http://weblogs.asp.net/blogs/sreejukg/clip_image001_6E03E17F.png)

## The reason for the error

The Visual Studio deploys your project to the site specified by the Site URL property. Once you deployed a visual web part to a site, later from Visual Studio change the Site URL property to another site, next time when you try to deploy the project, you will see this error.

## Resolution

The solution is clearly specified in the error message itself.

> “Use the force attribute to explicitly re-install the feature.”

In order to specify the Force attribute, expand the Features node in your project and expand it.

> [![clip_image002](http://weblogs.asp.net/blogs/sreejukg/clip_image002_thumb_39AF6C9F.png "clip_image002")](http://weblogs.asp.net/blogs/sreejukg/clip_image002_7ABDEC03.png)

Double click on the feature to open the feature.

> [![clip_image004](http://weblogs.asp.net/blogs/sreejukg/clip_image004_thumb_1CD5ABF0.jpg "clip_image004")](http://weblogs.asp.net/blogs/sreejukg/clip_image004_69F64155.jpg)

Click on the Manifest to modify the XML for the feature file and then click on the Edit options.

> [![clip_image006](http://weblogs.asp.net/blogs/sreejukg/clip_image006_thumb_00489443.jpg "clip_image006")](http://weblogs.asp.net/blogs/sreejukg/clip_image006_6BF2F484.jpg)

You can edit the manifest in the Edit options editor. You can edit the file here, or use the link “Open in XML editor” link to open the link in the XML editor. With XML editor, you will get the intellisense support.

> [![clip_image007](http://weblogs.asp.net/blogs/sreejukg/clip_image007_thumb_71513F5B.png "clip_image007")](http://weblogs.asp.net/blogs/sreejukg/clip_image007_7DBF6284.png)

Add the AlwaysForceInstall="TRUE" attribute to the Feature element. Once you modify the element, the modified element looks as follows.

> [![clip_image009](http://weblogs.asp.net/blogs/sreejukg/clip_image009_thumb_400254FB.jpg "clip_image009")](http://weblogs.asp.net/blogs/sreejukg/clip_image009_41B320CF.jpg)

Once you save the manifest, now try to deploy the project, you will find the project will deploy with out any error.

> [![clip_image010](http://weblogs.asp.net/blogs/sreejukg/clip_image010_thumb_1C85B096.png "clip_image010")](http://weblogs.asp.net/blogs/sreejukg/clip_image010_04CE7930.png)
